# GUIDE_03_Frontend.md - S3 + CloudFront + React 배포

## 1. 로컬 빌드 환경 준비

### 프로젝트 디렉토리 이동

```bash
cd ~/YOUR_PROJECT_PATH/frontend
```

### 빌드 실행

```bash
npm run build
```

**빌드 완료 확인:**
```bash
ls -la dist/
# index.html, assets/ 폴더 등 확인
```

---

## 2. S3 버킷 생성 및 설정

### 2.1 S3 버킷 생성

1. **S3** > **버킷 만들기**
2. **설정:**
   - 버킷 이름: `mediflow-frontend` (전 세계에서 고유해야 함)
   - 리전: `ap-northeast-2` (서울)
   - **객체 소유권:** `ACL 비활성화됨(권장)` 선택
   - **퍼블릭 액세스 차단:** **모두 해제** (CloudFront OAC 사용)
     - ⚠️ 경고 체크박스 체크: "현재 설정으로 인해..."
   - 버킷 버전 관리: 비활성화
   - 기본 암호화: 활성화 (SSE-S3)  
3. **버킷 만들기** 클릭

### 2.2 정적 웹 호스팅 설정

1. 생성한 버킷 (`mediflow-frontend`) 선택
2. **속성** 탭 > 맨 아래 **정적 웹 사이트 호스팅** 편집
3. **설정:**
   - 정적 웹 사이트 호스팅: **활성화**
   - 인덱스 문서: `index.html`
   - 오류 문서: `index.html` (React Router용 필수)
4. **변경 사항 저장**

---

## 3. 파일 업로드

### 3.2 웹 콘솔 방식

1. S3 > `mediflow-frontend` 버킷 > **업로드**
2. `dist/` 폴더의 **모든 파일과 폴더** 드래그 앤 드롭
3. **업로드** 클릭

**⚠️ 주의:** `dist` 폴더 자체가 아닌, `dist` 폴더 **내부의 파일들**을 업로드해야 함.

---

## 4. ACM 인증서 발급 (us-east-1 버지니아)

### ⚠️ CloudFront는 반드시 us-east-1 리전 인증서 사용

### 4.1 리전 변경

AWS 콘솔 우측 상단 리전을 **미국 동부(버지니아 북부) us-east-1**로 변경

### 4.2 인증서 요청

1. **Certificate Manager** (us-east-1) 접속
2. **인증서 요청**
3. **설정:**
   - 도메인 이름:
     - `mediflow.com`
     - `*.mediflow.com` (와일드카드)
   - 검증 방법: **DNS 검증**
4. **요청** 클릭

### 4.3 DNS 검증

1. 요청한 인증서 선택
2. **Route 53에서 레코드 생성** 버튼 클릭
3. 자동으로 CNAME 레코드 추가됨
4. 상태가 **발급됨**으로 변경될 때까지 대기 (5-30분)

**⚠️ 이미 서울 리전에서 발급받았어도 us-east-1에서 다시 발급 필요**

---

## 5. CloudFront 배포 생성

### 5.1 배포 생성

1. **CloudFront** > **배포 생성**
2. **원본 설정:**
   - 원본 도메인: `mediflow-frontend.s3.ap-northeast-2.amazonaws.com` 선택
     - ⚠️ S3 웹사이트 엔드포인트 **아님**, REST API 엔드포인트 선택
   - 이름: `S3-mediflow-frontend` (자동 생성됨)
   - 원본 액세스:
     - **Origin access control settings (recommended)** 선택
     - **Create new OAC** 클릭
       - 이름: `mediflow-oac`
       - 서명 요청(권장): **체크**
       - **생성**

3. **기본 캐시 동작:**
   - 뷰어 프로토콜 정책: **Redirect HTTP to HTTPS**
   - 허용된 HTTP 메서드: **GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE**
   - 캐시 키 및 원본 요청:
     - 캐시 정책: **CachingOptimized**
     - 원본 요청 정책: **CORS-S3Origin**

4. **설정:**
   - 가격 분류: **Use North America, Europe, Asia, Middle East, and Africa** (한국 포함)
   - 대체 도메인 이름(CNAME):
     - `mediflow.com`
     - `www.mediflow.com`
   - 사용자 지정 SSL 인증서: **us-east-1 ACM 인증서** 선택
   - 기본 루트 객체: `index.html`

5. **배포 생성** 클릭

**⚠️ 배포 완료까지 약 10-15분 소요**

---

## 6. S3 버킷 정책 업데이트 (OAC 보안)

### 6.1 배포 ID 확인

1. CloudFront > 배포 선택
2. **세부 정보** 탭에서 **배포 ID** 복사 (예: `E1234ABCDEFG`)

또는 AWS 콘솔 우측 상단 계정 이름 클릭 > **계정** 메뉴에서 확인

### 6.2 버킷 정책 업데이트

1. S3 > `mediflow-frontend` > **권한** 탭
2. **버킷 정책** > **편집**
3. 아래 JSON 붙여넣기 (**YOUR_AWS_ACCOUNT_ID**와 **YOUR_DISTRIBUTION_ID** 교체):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOAC",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mediflow-frontend/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::YOUR_AWS_ACCOUNT_ID:distribution/YOUR_DISTRIBUTION_ID"
        }
      }
    }
  ]
}
```

**예시:**
```json
"AWS:SourceArn": "arn:aws:cloudfront::YOUR_AWS_ACCOUNT_ID:distribution/YOUR_DISTRIBUTION_ID"
```

4. **변경 사항 저장**

---

## 7. CloudFront 오류 페이지 설정 (SPA 필수)

### React Router를 위한 필수 설정

1. CloudFront > 배포 선택 > **오류 페이지** 탭
2. **사용자 지정 오류 응답 생성** 클릭

**403 에러 처리:**
- HTTP 오류 코드: **403: Forbidden**
- 오류 응답 사용자 지정: **예**
- 응답 페이지 경로: `/index.html`
- HTTP 응답 코드: **200: OK**
- **생성** 클릭

**404 에러 처리:**
- HTTP 오류 코드: **404: Not Found**
- 오류 응답 사용자 지정: **예**
- 응답 페이지 경로: `/index.html`
- HTTP 응답 코드: **200: OK**
- **생성** 클릭

---

## 8. Route53 A 레코드 생성

### 8.1 CloudFront 도메인 확인

1. CloudFront > 배포 선택
2. **일반** 탭 > **배포 도메인 이름** 복사
   - 예: `d1a2b3c4d5e6.cloudfront.net`

### 8.2 루트 도메인 (mediflow.com)

1. **Route53** > 호스팅 영역 > `mediflow.com` 선택
2. **레코드 생성**
3. **설정:**
   - 레코드 이름: **비워둠** (루트 도메인)
   - 레코드 유형: **A**
   - 별칭: **예**
   - 트래픽 라우팅 대상:
     - **CloudFront 배포에 대한 별칭**
     - 배포: 드롭다운에서 CloudFront 배포 선택
4. **레코드 생성**

### 8.3 WWW 서브도메인 (선택)

1. **레코드 생성**
2. **설정:**
   - 레코드 이름: **www**
   - 레코드 유형: **CNAME**
   - 값: `mediflow.com`
   - TTL: **300**
3. **레코드 생성**

---

## 9. 캐시 무효화

### 배포 후 변경사항 즉시 반영

### 9.1 웹 콘솔

1. CloudFront > 배포 선택 > **무효화** 탭
2. **무효화 생성**
3. 객체 경로: `/*` 입력
4. **무효화 생성**

---
