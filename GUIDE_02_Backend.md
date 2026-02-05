# GUIDE\_02\_Backend.md - EC2 + ALB + Spring Boot 배포 

## 0\. [사전 준비] 로컬 프로젝트 설정 (내 컴퓨터에서)

### 1\) `build.gradle` 의존성 추가 (Health Check용)

```groovy
dependencies {
    // ... 기존 의존성들 ...
    
    // [필수] ALB 상태 검사를 위해 꼭 필요함!
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}
```

### 2\) `SecurityConfig.java` 수정

```java
// 1. /actuator/health 허용
.requestMatchers("/actuator/health").permitAll()

// 2. CORS 설정에 실서버 도메인 추가
configuration.setAllowedOriginPatterns(Arrays.asList(
    "http://localhost:3000",
    "https://mediflow.com",
    "https://www.mediflow.com"
));
```

### 3\) `application-prod.yml` 생성

`src/main/resources/application-prod.yml` 파일을 만들고 변수(`${...}`)로 설정 채우기. (DB, OAuth 주소 등)

### 4\) 깃허브 푸시

```bash
git add .
git commit -m "Prepare for production deployment"
git push
```

-----

## 1\. EC2 인스턴스 생성

### 웹 콘솔

1.  **EC2** \> **인스턴스 시작**
2.  **설정:**
      - 이름: `mediflow-backend`
      - AMI: **Amazon Linux 2023** (추천)
      - 인스턴스 유형: `t3.small` (프리티어)
      - 키 페어: 새로 생성 (`mediflow-backend`)
3.  **네트워크 설정:**
      - 퍼블릭 IP 자동 할당: **활성화**
      - 보안 그룹: **새로 생성** (`mediflow-backend-sg`)
          - SSH (22): **내 IP**
          - HTTP (80): 0.0.0.0/0
          - HTTPS (443): 0.0.0.0/0
          - 사용자 지정 TCP (**9005**): 0.0.0.0/0 (나중에 ALB 보안 그룹 ID로 변경 권장)
4.  **스토리지:** 30GB gp3

-----

## 2\. EC2 접속 & DB 초기화

### 키 파일 권한 설정 (필수)
```bash
cd ~/Downloads
chmod 400 mediflow-backend.pem
```

### SSH 접속
```bash
ssh -i ~/Downloads/mediflow-backend.pem ec2-user@EC2_PUBLIC_IP
```

예시:
```bash
ssh -i ~/Downloads/mediflow-backend.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

**중요: 이 단계 이후에 GUIDE\_01의 데이터베이스 설정 진행합니다.**

-----

## 3\. 서버 환경 구축

```bash
# 업데이트 및 설치
sudo yum update -y
sudo yum install java-21-amazon-corretto-devel -y
sudo yum install git -y
```

-----

## 4\. 애플리케이션 배포 (Prod 모드)

### 저장소 클론

```bash
cd ~
git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY/backend
```

### 환경 변수(.env) 작성

```bash
vi .env
```

**[입력 내용 예시 - 실제 값으로 변경 필수]**

```env
SERVER_PORT=YOUR_SERVER_PORT
DB_HOST=YOUR_RDS_ENDPOINT
DB_PORT=YOUR_RDS_PORT
DB_NAME=YOUR_RDS_DB_NAME
DB_USERNAME=YOUR_RDS_USERNAME
DB_PASSWORD=YOUR_RDS_PASSWORD
JWT_SECRET=YOUR_JWT_SECRET
JWT_ACCESS_TOKEN_EXPIRATION=YOUR_JWT_ACCESS_TOKEN_EXPIRATION
JWT_REFRESH_TOKEN_EXPIRATION=YOUR_JWT_REFRESH_TOKEN_EXPIRATION
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
KAKAO_CLIENT_ID=your-kakao-client-id
KAKAO_CLIENT_SECRET=your-kakao-client-secret
MAIL_USERNAME=your-naver-id@naver.com
MAIL_PASSWORD=your-naver-password
DRUG_API_SERVICE_KEY=your-drug-api-key
GEMINI_API_KEY=your-gemini-api-key
GOOGLE_REDIRECT_URI=YOUR_GOOGLE_REDIRECT_URI
KAKAO_REDIRECT_URI=YOUR_KAKAO_REDIRECT_URI
```
**저장: ESC → :wq → Enter**

### 빌드 및 실행 (Prod 프로필 적용)

```bash
# 1. 실행 권한
chmod +x gradlew

# 2. 기존 프로세스 종료 (포트 충돌 방지)
pkill -9 -f java

# 3. 빌드 (테스트 제외)
./gradlew clean build -x test

# 4. 실행 (prod 프로필 활성화)
nohup java -jar -Dspring.profiles.active=prod build/libs/emr-0.0.1-SNAPSHOT.jar > app.log 2>&1 &

# 5. 로그 확인
tail -f app.log
```

  * `Ctrl + C`로 로그 나가기.
  * 확인: `curl -v http://localhost:9005/actuator/health` -\> `200 OK`, `{"status":"UP"}` 뜨면 성공.
curl -v http://localhost:9000/actuator/health
-----

## 5\. ALB (로드밸런서) 구성

### 1단계: 타겟 그룹 (Target Group)

1. EC2 > 타겟 그룹 > 생성
2. 설정:
    - 타겟 유형: 인스턴스
    - 이름: `mediflow-backend-tg`
    - 프로토콜: HTTP
    - 포트: 9005
    - VPC: 기본 VPC
    - 헬스 체크:
        - 프로토콜: HTTP
        - 경로: `/actuator/health` (또는 `/api/health`)
        - 정상 임계값: 2
        - 비정상 임계값: 2
        - 제한 시간: 5초
        - 간격: 30초
3. 인스턴스 등록: `mediflow-backend` 선택

### ALB 생성
1. EC2 > 로드 밸런서 > 생성 > Application Load Balancer
2. 설정:
    - 이름: `mediflow-alb`
    - 체계: 인터넷 경계
    - IP 주소 유형: IPv4
    - VPC: 기본 VPC
    - 가용 영역: 최소 2개 선택
    - 보안 그룹: 새로 생성(인바운드 규칙)
        - HTTP (80): 0.0.0.0/0
        - HTTPS (443): 0.0.0.0/0
3. 리스너:
    - HTTP:80 → `mediflow-backend-tg`로 전달

-----

## 6\. Route53 & ACM (HTTPS 설정)

### 1단계: 도메인 연결

1. **Route53** 호스팅 영역 (`mediflow.com`) 생성
2. NS 레코드 4개를 **도메인 등록업체 네임서버 설정**에 입력(뒤에 .없애기)
3. 전파 대기 (DNS Checker 확인)

### 2단계: 인증서 발급 (서울 리전)

1. **ACM** (서울) \> 인증서 요청. 
2. 도메인: `mediflow.com`, `*.mediflow.com` (와일드카드 필수).
3. 생성 후 **[Route 53에서 레코드 생성]** 버튼 클릭.
4. 자동으로 CNAME 레코드 추가됨
5. 5-30분 대기 → 상태: 발급됨

### 3단계: HTTPS 리스너 추가

1. EC2 > 로드 밸런서 > `mediflow-alb` 선택
2. 리스너 > 리스너 추가
3. 설정:
   - 프로토콜: HTTPS:443
   - 기본 SSL/TLS 인증서: ACM 인증서 선택
   - 기본 작업: `mediflow-backend-tg`로 전달

### HTTP → HTTPS 리디렉션 
1. HTTP:80 리스너 편집
2. 기본 작업: URL로 리디렉션
   - 프로토콜: HTTPS
   - 포트: 443
   - 상태 코드: 301

-----

## 7\. 최종 도메인 연결 (api 서브도메인)

1. Route53 > 호스팅 영역 > `mediflow.com`
2. 레코드 생성:
   - 이름: api
   - 레코드 유형: A
   - 별칭: 예
   - 트래픽 라우팅 대상: Application/Classic Load Balancer
   - 리전: ap-northeast-2
   - 로드 밸런서: `mediflow-alb` 선택

**접속 테스트:** `https://api.mediflow.com/actuator/health`

-----