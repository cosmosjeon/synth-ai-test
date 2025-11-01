# Clerk 인증 설정 가이드

이 프로젝트에서 Clerk 인증을 설정하는 방법을 안내합니다.

## 1. Clerk 계정 생성 및 애플리케이션 설정

1. [Clerk 대시보드](https://dashboard.clerk.com/)에 접속하여 계정을 생성하거나 로그인합니다.
2. 새 애플리케이션을 생성하거나 기존 애플리케이션을 선택합니다.
3. 애플리케이션 이름과 기본 설정을 완료합니다.

## 2. 필요한 Clerk 키 확인

Clerk 대시보드에서 다음 키들을 찾아야 합니다:

1. **API Keys** 섹션으로 이동합니다.
2. 다음 키들을 확인합니다:
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (Publishable Key)
   - `CLERK_SECRET_KEY` (Secret Key)

## 3. 환경 변수 파일 생성

프로젝트 루트(`synth-ui/`) 디렉토리에 `.env.local` 파일을 생성합니다.

```bash
cd synth-ui
touch .env.local
```

## 4. 환경 변수 설정

`.env.local` 파일에 다음 내용을 추가합니다:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# 기타 필요한 환경 변수들
OPENAI_API_KEY=your_openai_key
KV_URL=your_kv_url
KV_REST_API_URL=your_kv_rest_api_url
KV_REST_API_TOKEN=your_kv_rest_api_token
KV_REST_API_READ_ONLY_TOKEN=your_kv_rest_api_read_only_token
```

### 키 값 찾는 방법:

1. **Publishable Key (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`)**:

   - Clerk 대시보드 → API Keys 섹션
   - "Publishable key" 섹션에서 복사
   - `pk_test_...` 또는 `pk_live_...` 형식

2. **Secret Key (`CLERK_SECRET_KEY`)**:
   - Clerk 대시보드 → API Keys 섹션
   - "Secret keys" 섹션에서 "Show key" 클릭
   - `sk_test_...` 또는 `sk_live_...` 형식

## 5. 환경 변수 확인

설정이 완료되었는지 확인하려면:

```bash
npm run dev
```

개발 서버가 정상적으로 실행되고, 브라우저에서 `/sign-in` 또는 `/sign-up` 페이지가 정상적으로 표시되는지 확인합니다.

## 6. 프로덕션 환경 설정

프로덕션 환경에서는:

1. Clerk 대시보드에서 Production 키를 생성합니다.
2. 배포 플랫폼(Vercel 등)의 환경 변수 설정에 다음을 추가합니다:
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (Production 키)
   - `CLERK_SECRET_KEY` (Production Secret 키)

## 7. 추가 Clerk 설정 (선택사항)

### 인증 방법 설정

Clerk 대시보드에서 다음을 설정할 수 있습니다:

- 이메일/비밀번호 인증
- 소셜 로그인 (Google, GitHub 등)
- OAuth 설정

### 프론트엔드 설정 확인

현재 프로젝트의 `ClerkProvider`는 기본 설정으로 되어 있습니다. 추가 옵션이 필요하면 `components/providers.tsx`를 수정할 수 있습니다.

## 8. 문제 해결

### 일반적인 오류:

1. **"Missing publishable key" 오류**:

   - `.env.local` 파일에 `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`가 제대로 설정되었는지 확인
   - 개발 서버를 재시작 (`Ctrl+C` 후 `npm run dev`)

2. **"Invalid secret key" 오류**:

   - `CLERK_SECRET_KEY`가 올바른지 확인
   - 키에 공백이나 따옴표가 없는지 확인

3. **환경 변수가 로드되지 않는 경우**:
   - `.env.local` 파일이 `synth-ui/` 디렉토리에 있는지 확인
   - 파일 이름이 정확히 `.env.local`인지 확인 (`.env.local.txt` 아님)
   - 개발 서버를 완전히 재시작

## 9. 기타 환경 변수 설정 가이드

### OPENAI_API_KEY (OpenAI API 키)

**어디서 찾나요?**

1. [OpenAI Platform](https://platform.openai.com/)에 로그인
2. 좌측 메뉴에서 **API keys** 클릭
3. **Create new secret key** 버튼 클릭
4. 생성된 키를 복사하여 사용
   - 형식: `sk-proj-...` 또는 `sk-...`
   - ⚠️ 키는 한 번만 표시되므로 안전하게 저장하세요

**비용 정보**: OpenAI API는 사용량 기반 과금입니다. [가격표](https://openai.com/pricing) 참고

**대안**: OpenAI 대신 다른 LLM을 사용하려면:

- `ANTHROPIC_API_KEY` (Claude)
- `GOOGLE_GENERATIVE_AI_API_KEY` (Gemini)
- `MISTRAL_API_KEY` (Mistral)

### KV (Vercel KV / Redis) 관련 키들

프로젝트는 Vercel KV(Redis)를 사용하여 채팅 데이터를 저장합니다.

**어디서 찾나요?**

#### 방법 1: Vercel 대시보드에서 설정

1. [Vercel 대시보드](https://vercel.com/dashboard)에 로그인
2. 프로젝트 선택 또는 새 프로젝트 생성
3. **Storage** 탭으로 이동
4. **Create Database** → **KV** 선택
5. 데이터베이스 생성 후 다음 값들이 자동으로 제공됩니다:
   - `KV_URL`: Redis 연결 URL
   - `KV_REST_API_URL`: REST API 엔드포인트
   - `KV_REST_API_TOKEN`: REST API 인증 토큰
   - `KV_REST_API_READ_ONLY_TOKEN`: 읽기 전용 토큰 (선택사항)

#### 방법 2: Vercel CLI 사용

```bash
# Vercel CLI 설치 (없는 경우)
npm i -g vercel

# 로그인
vercel login

# 프로젝트 연결
cd synth-ui
vercel link

# KV 스토리지 생성
vercel kv create
```

생성 후 `vercel env pull` 명령어로 환경 변수를 가져올 수 있습니다.

#### 방법 3: 외부 Redis 사용 (Upstash 등)

**Upstash Redis 사용 시:**

1. [Upstash 콘솔](https://console.upstash.com/) 접속
2. Redis 데이터베이스 생성
3. **Details** 페이지에서 다음 정보 확인:
   - `UPSTASH_REDIS_REST_URL` → `KV_REST_API_URL`로 사용
   - `UPSTASH_REDIS_REST_TOKEN` → `KV_REST_API_TOKEN`으로 사용

**Upstash를 사용하는 경우 `.env.local` 예시:**

```env
KV_REST_API_URL=https://your-redis.upstash.io
KV_REST_API_TOKEN=your_upstash_token_here
KV_REST_API_READ_ONLY_TOKEN=your_readonly_token_here  # 선택사항
```

**일반 Redis 사용 시:**

- `KV_URL=redis://username:password@host:port` 형식 사용
- 또는 `redis://localhost:6379` (로컬 개발용)

### 환경 변수 체크리스트

프로젝트에 필요한 모든 환경 변수:

```env
# ✅ 필수: Clerk 인증
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# ✅ 필수: OpenAI 또는 다른 LLM API
OPENAI_API_KEY=sk-...
# 또는
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_GENERATIVE_AI_API_KEY=...
MISTRAL_API_KEY=...

# ✅ 필수: Vercel KV (Redis)
KV_URL=redis://...
KV_REST_API_URL=https://...
KV_REST_API_TOKEN=...
KV_REST_API_READ_ONLY_TOKEN=...  # 선택사항
```

### 빠른 설정 가이드 (순서대로)

1. **Clerk 설정** (인증용)

   - https://dashboard.clerk.com/
   - Publishable Key, Secret Key 복사

2. **OpenAI API 키** (AI 기능용)

   - https://platform.openai.com/api-keys
   - 새 키 생성

3. **Vercel KV** (데이터 저장용)
   - https://vercel.com/dashboard
   - Storage → KV 생성
   - 또는 https://console.upstash.com/ (무료 플랜 제공)

## 참고 자료

- [Clerk 공식 문서](https://clerk.com/docs)
- [Next.js 환경 변수 문서](https://nextjs.org/docs/basic-features/environment-variables)
- [Clerk Next.js 통합 가이드](https://clerk.com/docs/quickstarts/nextjs)
- [Vercel KV 문서](https://vercel.com/docs/storage/vercel-kv)
- [OpenAI API 문서](https://platform.openai.com/docs)
- [Upstash Redis 문서](https://docs.upstash.com/redis)
