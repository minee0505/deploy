# GUIDE_00_사전준비.md - API 키 및 OAuth 클라이언트 발급

## 1. OpenAI API 키 발급

### 1.1 OpenAI 계정 생성 및 API 키 발급

1. **OpenAI Platform 접속**
   - https://platform.openai.com/ 접속
   - 회원가입 또는 로그인

2. **API 키 생성**
   - 우측 상단 프로필 클릭 > **API keys** 메뉴
   - **Create new secret key** 클릭
   - 이름 입력 (예: `mediflow-backend`)
   - **Create secret key** 클릭
   - **⚠️ 중요: 생성된 키를 즉시 복사하여 안전한 곳에 보관** (다시 볼 수 없음)

3. **Realtime API 접근 확인**
   - Realtime API는 **유료 계정**만 사용 가능
   - Settings > Billing > **Add payment method** 에서 결제 수단 등록
   - 최소 $5 충전 권장

4. **사용량 제한 설정 (선택)**
   - Settings > Limits 에서 월 사용량 제한 설정 가능

---

## 2. OAuth2 클라이언트 발급

### 2.1 Google OAuth 클라이언트

1. **Google Cloud Console 접속**
   - https://console.cloud.google.com/ 접속
   - 로그인 후 프로젝트 생성: **새 프로젝트** 클릭
   - 프로젝트 이름: `mediflow` 입력 후 **만들기**

2. **OAuth 동의 화면 구성**
   - 좌측 메뉴 > **API 및 서비스** > **OAuth 동의 화면**
   - User Type: **외부** 선택 후 **만들기**
   - 앱 정보:
     - 앱 이름: `MediFlow`
     - 사용자 지원 이메일: YOUR_EMAIL
     - 개발자 연락처: YOUR_EMAIL
   - 범위: **저장 후 계속** (기본값 유지)
   - 테스트 사용자: YOUR_EMAIL 추가
   - **저장 후 계속**

3. **사용자 인증 정보 만들기**
   - 좌측 메뉴 > **사용자 인증 정보** > **사용자 인증 정보 만들기** > **OAuth 클라이언트 ID**
   - 애플리케이션 유형: **웹 애플리케이션**
   - 이름: `mediflow-backend`
   - 승인된 리디렉션 URI:
     - 로컬: `http://localhost:9090/login/oauth2/code/google`
     - 프로덕션: `https://api.mediflow.com/login/oauth2/code/google`
   - **만들기** 클릭
   - 생성된 **클라이언트 ID**와 **클라이언트 보안 비밀** 복사

---

### 2.2 Kakao OAuth 클라이언트

1. **Kakao Developers 접속**
   - https://developers.kakao.com/ 접속
   - 카카오 계정으로 로그인

2. **애플리케이션 추가**
   - **내 애플리케이션** > **애플리케이션 추가하기**
   - 앱 이름: `MediFlow`
   - 사업자명: 개인 (YOUR_NAME)
   - **저장** 클릭

3. **앱 키 확인**
   - 생성된 앱 선택 > **앱 키** 탭
   - **REST API 키** 복사 → 이게 `KAKAO_CLIENT_ID`

4. **카카오 로그인 활성화**
   - 좌측 메뉴 > **카카오 로그인** > **활성화 설정** ON

5. **Redirect URI 설정**
   - **카카오 로그인** > **Redirect URI**
   - **Redirect URI 등록** 클릭:
     - 로컬: `http://localhost:9090/login/oauth2/code/kakao`
     - 프로덕션: `https://api.mediflow.com/login/oauth2/code/kakao`

6. **Client Secret 발급 (필수)**
   - 좌측 메뉴 > **보안** > **Client Secret**
   - **코드 생성** 클릭
   - 활성화 상태: **ON** 설정
   - 생성된 코드 복사 → 이게 `KAKAO_CLIENT_SECRET`

7. **동의 항목 설정**
   - 좌측 메뉴 > **카카오 로그인** > **동의 항목**
   - **닉네임**: 필수 동의
   - **카카오계정(이메일)**: 필수 동의

---

### 2.3 Naver OAuth 클라이언트

1. **Naver Developers 접속**
   - https://developers.naver.com/ 접속
   - 네이버 계정으로 로그인

2. **애플리케이션 등록**
   - **Application** > **애플리케이션 등록**
   - 애플리케이션 이름: `MediFlow`
   - 사용 API: **네이버 로그인** 체크
   - 로그인 오픈 API 서비스 환경:
     - **PC 웹** 체크
     - 서비스 URL: `https://mediflow.com` (임시로 입력)
     - Callback URL:
       - 로컬: `http://localhost:9090/login/oauth2/code/naver`
       - 프로덕션: `https://api.mediflow.com/login/oauth2/code/naver`

3. **애플리케이션 정보 확인**
   - 등록 완료 후 **내 애플리케이션** 클릭
   - **Client ID** 복사 → `NAVER_CLIENT_ID`
   - **Client Secret** 복사 → `NAVER_CLIENT_SECRET`

4. **회원 정보 제공 동의 항목**
   - 필수: **이름**, **이메일**
   - 선택: **프로필 이미지** (선택사항)

---

## 3. Gmail SMTP 설정 (이메일 인증용)

### 3.1 Google 2단계 인증 활성화

1. **Google 계정 관리** 접속
   - https://myaccount.google.com/ 접속
   - 좌측 **보안** 메뉴

2. **2단계 인증 설정**
   - **2단계 인증** 클릭
   - 본인 확인 후 **시작하기**
   - 휴대전화 번호 입력 후 인증

### 3.2 앱 비밀번호 생성

1. **앱 비밀번호 페이지 접속**
   - https://myaccount.google.com/apppasswords
   - (또는 Google 계정 > 보안 > 2단계 인증 > 앱 비밀번호)

2. **앱 비밀번호 생성**
   - 앱 선택: **메일**
   - 기기 선택: **기타(맞춤 이름)** → `MediFlow Backend` 입력
   - **생성** 클릭
   - 생성된 16자리 비밀번호 복사 (공백 제거)
   - 이게 `MAIL_PASSWORD`

---

## 4. JWT Secret 생성

### 4.1 Mac 터미널에서 생성

```bash
openssl rand -base64 64
```

### 4.2 온라인 생성기 사용 (대안)

- https://generate-secret.vercel.app/64
- 또는 https://www.grc.com/passwords.htm

**⚠️ 주의:** 최소 256비트 (32바이트) 이상의 랜덤 문자열 사용

---

## 5. .env 파일 작성

### 5.1 로컬 개발용 (.env)

**백엔드 루트 디렉토리**에 `.env` 파일 생성:

```env
# ===== Database Configuration =====
DB_HOST=localhost
DB_PORT=3306
DB_NAME=mediflowdb
DB_USER=root
DB_PASS=YOUR_DB_PASSWORD

# ===== Spring Configuration =====
SPRING_PROFILES_ACTIVE=local
SERVER_PORT=9090
JPA_DDL_AUTO=create-drop

# ===== AI Configuration =====
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4o-mini
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=2000

# ===== JWT Configuration =====
JWT_SECRET=YOUR_JWT_SECRET_KEY_64_CHARS
JWT_ACCESS_TOKEN_EXPIRATION=3600000
JWT_REFRESH_TOKEN_EXPIRATION=1209600000

# ===== Cookie Configuration =====
COOKIE_ACCESS_TOKEN_NAME=accessToken
COOKIE_REFRESH_TOKEN_NAME=refreshToken
COOKIE_DOMAIN=localhost
COOKIE_PATH=/
COOKIE_ACCESS_TOKEN_MAX_AGE=3600
COOKIE_REFRESH_TOKEN_MAX_AGE=1209600
COOKIE_SECURE=false
COOKIE_SAME_SITE=Lax

# ===== CORS Configuration =====
CORS_ALLOWED_ORIGINS=http://localhost:5050
FRONTEND_BASE_URL=http://localhost:5050
OAUTH_REDIRECT_BASE_URL=http://localhost:9090

# ===== Email Configuration =====
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=YOUR_EMAIL@gmail.com
MAIL_PASSWORD=YOUR_GMAIL_APP_PASSWORD

# ===== OAuth2 Configuration =====
KAKAO_CLIENT_ID=YOUR_KAKAO_CLIENT_ID
KAKAO_CLIENT_SECRET=YOUR_KAKAO_CLIENT_SECRET

GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET

NAVER_CLIENT_ID=YOUR_NAVER_CLIENT_ID
NAVER_CLIENT_SECRET=YOUR_NAVER_CLIENT_SECRET

# ===== Scheduler Configuration =====
SCHEDULER_CLEANUP_TEMPORARY_DATA_HOURS=1
SCHEDULER_CLEANUP_REFRESH_TOKEN_DAYS=14
```

### 5.2 프로덕션용 (.env.prod)

**나중에 EC2에서 작성할 파일** (GUIDE_02에서 진행):

```env
# ===== Database Configuration =====
DB_HOST=YOUR_RDS_ENDPOINT
DB_PORT=3306
DB_NAME=mediflowdb
DB_USER=admin
DB_PASS=YOUR_STRONG_DB_PASSWORD

# ===== Spring Configuration =====
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=9090
JPA_DDL_AUTO=update

# ===== AI Configuration =====
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4o-mini
OPENAI_TEMPERATURE=0.7
OPENAI_MAX_TOKENS=2000

# ===== JWT Configuration =====
JWT_SECRET=YOUR_PRODUCTION_JWT_SECRET_KEY
JWT_ACCESS_TOKEN_EXPIRATION=3600000
JWT_REFRESH_TOKEN_EXPIRATION=1209600000

# ===== Cookie Configuration =====
COOKIE_ACCESS_TOKEN_NAME=accessToken
COOKIE_REFRESH_TOKEN_NAME=refreshToken
COOKIE_DOMAIN=.mediflow.com
COOKIE_PATH=/
COOKIE_ACCESS_TOKEN_MAX_AGE=3600
COOKIE_REFRESH_TOKEN_MAX_AGE=1209600
COOKIE_SECURE=true
COOKIE_SAME_SITE=None

# ===== CORS Configuration =====
CORS_ALLOWED_ORIGINS=https://mediflow.com,https://www.mediflow.com
FRONTEND_BASE_URL=https://mediflow.com
OAUTH_REDIRECT_BASE_URL=https://api.mediflow.com

# ===== Email Configuration =====
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=YOUR_EMAIL@gmail.com
MAIL_PASSWORD=YOUR_GMAIL_APP_PASSWORD

# ===== OAuth2 Configuration =====
KAKAO_CLIENT_ID=YOUR_KAKAO_CLIENT_ID
KAKAO_CLIENT_SECRET=YOUR_KAKAO_CLIENT_SECRET

GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET

NAVER_CLIENT_ID=YOUR_NAVER_CLIENT_ID
NAVER_CLIENT_SECRET=YOUR_NAVER_CLIENT_SECRET

# ===== Scheduler Configuration =====
SCHEDULER_CLEANUP_TEMPORARY_DATA_HOURS=1
SCHEDULER_CLEANUP_REFRESH_TOKEN_DAYS=14
```

---

## 6. .gitignore 확인 (보안 필수)

**⚠️ 절대 Git에 커밋하면 안 되는 파일들:**

```gitignore
# Environment Variables
.env
.env.*
*.env

# IDE
.idea/
*.iml
.vscode/

# Build
build/
target/
*.jar
!gradle-wrapper.jar
```

---
