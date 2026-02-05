# GUIDE_01_DB.md - RDS (MariaDB) 구축

## 1. RDS 파라미터 그룹 생성

### 웹 콘솔

1.  **RDS** \> **파라미터 그룹** \> **파라미터 그룹 생성**
2.  **설정:**
      - 그룹 이름: `mediflow-mariadb-params`
      - 엔진 패밀리: `mariadb10.11`
3.  **생성 후 [편집] 클릭하여 아래 값 검색 및 변경:**
      - `time_zone`: `Asia/Seoul`
      - `character_set_server`: `utf8mb4`
      - `character_set_client`: `utf8mb4`
      - `character_set_connection`: `utf8mb4`
      - `character_set_database`: `utf8mb4`
      - `character_set_filesystem`: `utf8mb4`
      - `character_set_results`: `utf8mb4`
      - `collation_server`: `utf8mb4_unicode_ci`
      - `collation_connection`: `utf8mb4_unicode_ci`
4.  **변경 사항 저장**

-----

## 2. 보안 그룹 생성

### 웹 콘솔

**※ 중요:** 나중에 EC2와 연결할 때 **[RDS 데이터베이스 연결]** 기능을 사용할 것이므로, 여기서는 기본 껍데기만 만듭니다.

1.  **EC2** \> **보안 그룹** \> **보안 그룹 생성**
2.  **설정:**
      - 보안 그룹 이름: `mediflow-rds-sg`
      - 설명: `RDS Security Group`
      - VPC: 기본 VPC 선택
3.  **인바운드 규칙:**
      - 유형: `MYSQL/Aurora` (3306)
      - 소스: **내 IP** (내 컴퓨터에서 접속 테스트용)
      - *참고: EC2 접속 허용은 나중에 자동 설정됩니다.*
4.  **보안 그룹 생성** 클릭

-----

## 3\. RDS 인스턴스 생성

### 웹 콘솔 

1.  **RDS** \> **데이터베이스 생성**
2.  **설정:**
      - 엔진 옵션: `MariaDB`
      - 엔진 버전: `10.11.11` (또는 최신)
      - 템플릿: **프리 티어**
      - DB 인스턴스 식별자: `mediflow-db`
      - 마스터 사용자 이름: `admin`
      - 마스터 암호: `YOUR_STRONG_PASSWORD` (직접 입력)
      - 인스턴스 구성: `db.t4g.micro` (프리티어 호환)
      - 스토리지: `20 GiB`, `gp3`
      - 연결:
          - 퍼블릭 액세스: **아니요**
          - 기존 VPC 보안 그룹: `mediflow-rds-sg` 선택 (기본값인 default는 제거)
      - 추가 구성:
          - 초기 데이터베이스 이름: `mediflowdb` (선택 사항)
          - DB 파라미터 그룹: `mediflow-mariadb-params`
          - 백업 보존 기간: `7일`
3.  **데이터베이스 생성** 클릭

### application-prod.yml 업데이트
```yaml
spring:
  datasource:
    url: jdbc:mariadb://mediflow-db.xxxxxx.ap-northeast-2.rds.amazonaws.com:3306/mediflowdb?serverTimezone=Asia/Seoul
    username: admin
    password: YOUR_SECURE_PASSWORD
```

-----

## 4\. EC2 연결 설정 (자동 보안 그룹)

**※ RDS가 '사용 가능' 상태가 된 후 진행**

1.  RDS 대시보드에서 `mediflow-db` 선택.
2.  **[작업]** \> **[EC2 연결 설정]** 클릭.
3.  생성한 EC2 인스턴스(`mediflow-backend`) 선택 후 계속 진행.
4.  **결과:** AWS가 자동으로 `rds-ec2-xxx` 보안 그룹을 생성하여 연결해줌.

-----

## 5\. 데이터베이스 설정 (EC2 접속 후 실행)

**중요: 이 단계는 GUIDE\_02의 EC2 접속 이후에 수행합니다.**

### 1\) EC2 접속 및 클라이언트 설치

```bash
# EC2 터미널에서 실행
sudo yum install -y mariadb105
```

### 2\) DB 접속

```bash
mysql -h YOUR_RDS_ENDPOINT -u admin -p
```

```sql
CREATE DATABASE mediflowdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
SHOW DATABASES;
EXIT;
```

### 3\) 한글 설정 적용 

이미 DB가 존재할 경우 `CREATE` 대신 `ALTER`를 사용하여 설정을 변경합니다.

```sql
-- DB가 있는지 확인
SHOW DATABASES;

-- 기존 DB의 문자셋 변경 (한글/이모지 지원)
ALTER DATABASE mediflowdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 확인 후 종료
USE mediflowdb;
SELECT @@character_set_database, @@collation_database;
EXIT;
```
-----