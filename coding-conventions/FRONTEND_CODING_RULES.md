# PlanWith Frontend Coding Rules

Cursor에 Frontend 작업(생성·수정·lint/type-check/test/build)을 요청할 때 이 문서를 따른다.
요약: `coding-conventions/프로젝트 코드 작성 규칙.txt`

## 기본 설정

```
프로젝트명: planwith-frontend
프레임워크: Next.js
UI: React
언어: TypeScript
Node.js: LTS
라우팅: App Router
패키지 관리자: npm
포트: 3000
```

- Frontend에는 Eureka Client나 Spring Cloud 관련 설정을 추가하지 않는다.
- Frontend는 Discovery Server와 Backend Service의 주소를 알지 않는다.
- 호출 경로: `Frontend → Gateway → Backend`
- 설명만 하지 말고 실제 파일을 생성·수정하고 Lint, 타입 검사, 테스트 및 Production Build까지 실행한다.
- 기존 프로젝트가 있으면 덮어쓰지 말고 분석 후 필요한 부분만 수정한다.

## 환경변수

```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
API_INTERNAL_BASE_URL=http://gateway:8000
```

사용 기준:

```
브라우저 코드: NEXT_PUBLIC_API_BASE_URL
Next.js 서버 코드: API_INTERNAL_BASE_URL
```

금지:

```
http://localhost:8080
http://backend:8080
lb://planwith-backend
http://localhost:8761
```

`.env.example`을 생성한다.
README에 `NEXT_PUBLIC_` 환경변수는 Build 시점에 고정될 수 있음을 기록한다.

## 디렉터리 구조

Atomic Design + Feature 기반:

```
src
├── app
│   ├── login
│   ├── dashboard
│   ├── layout.tsx
│   ├── page.tsx
│   ├── loading.tsx
│   ├── error.tsx
│   └── not-found.tsx
├── components
│   ├── atoms
│   ├── molecules
│   ├── organisms
│   └── templates
├── features
│   ├── auth
│   ├── system
│   └── realtime
├── lib
│   ├── api
│   ├── auth
│   ├── env
│   └── sse
└── shared
    ├── constants
    ├── hooks
    ├── types
    └── utils
```

- TypeScript Strict 활성화
- `any` 사용 금지

## API 계약

```typescript
interface FieldError {
  field: string;
  message: string;
}

interface ApiError {
  code: string;
  message: string;
  fieldErrors: FieldError[];
}

interface ApiResponse<T> {
  success: boolean;
  data: T | null;
  error: ApiError | null;
  timestamp: string;
}

interface TokenResponse {
  tokenType: "Bearer";
  accessToken: string;
  accessTokenExpiresIn: number;
  user: {
    userId: string;
    roles: ("USER" | "ADMIN")[];
    scopes: string[];
  };
}
```

로그인과 Refresh는 동일한 `TokenResponse`를 사용한다.

## API Client

```
src/lib/api
├── api-client.ts
├── authenticated-fetch.ts
├── api-error.ts
└── types.ts
```

지원: Gateway Base URL / 공통 Header / ApiResponse 처리 / HTTP·Network·JSON 오류 / Access Token / 401 자동 Refresh / 요청 취소

## Token 저장

Access Token:

```
메모리에서만 관리
localStorage / sessionStorage / IndexedDB / JavaScript Cookie / URL / Console 출력 금지
```

Refresh Token:

```
HttpOnly Cookie
JavaScript에서 읽지 않음
요청 Body·URL에 포함하지 않음
```

인증 Cookie가 필요한 요청: `credentials: "include"`

## 인증 API (모두 Gateway로)

```
POST /api/v1/auth/signup
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
POST /api/v1/auth/logout-all
```

## AuthProvider

관리: `status` `user` `accessToken` `login` `refresh` `logout` `logoutAll` `isAuthenticated`

```typescript
type AuthStatus =
  | "initializing"
  | "authenticated"
  | "unauthenticated";
```

- 앱 시작 시 Refresh API를 한 번 호출한다.
- React Strict Mode에서도 초기 Refresh가 중복 실행되지 않도록 Single-flight.

## 401 자동 Refresh

```
보호 API 요청 → 401 → Refresh → Access Token 교체 → 기존 요청 한 번 재시도
```

규칙:

```
동시 401은 하나의 Refresh Promise 공유
Refresh API는 자동 Refresh 대상에서 제외
원 요청은 최대 한 번 재시도
무한 재시도 금지
Refresh 실패 시 인증 상태 제거
```

## 페이지

```
/login
/dashboard  (Client-side Guard)
```

- 실제 보안 검증은 Gateway가 담당한다.
- Build 시 Gateway API를 호출하지 않는다.

## Health

```
GET /api/v1/system/health
```

브라우저 실행 이후 호출. Gateway가 없어도 Production Build는 성공해야 한다.

## SSE

Demo:

```
GET  /api/v1/stream/demo
POST /api/v1/stream/demo/publish
```

EventSource: `${NEXT_PUBLIC_API_BASE_URL}/api/v1/stream/demo`

규칙: EventSource 중복 생성 금지 / Unmount 시 `close()` / 이벤트 ID 중복 방지 / JSON 오류 처리 / 연결 상태 / Native 자동 재연결

사용자 SSE:

```
POST /api/v1/sse/tickets  (Access Token)
GET  /api/v1/stream/user?ticket=...
```

Access Token을 EventSource URL에 포함하지 않는다.

## CORS 및 Cookie

- 인증 관련 요청: `credentials: "include"`
- Frontend에서 임의 CSRF Token을 생성하지 않는다.
- Gateway Origin 검증 구조를 전제로 한다.

## 테스트 (최소)

Gateway/Backend/Discovery 없이도 통과:

```
API Client
로그인 성공 및 실패
ApiResponse 처리 / TokenResponse 타입
Access Token 메모리 저장 / 영구 저장소 미사용
초기 Refresh / 초기 Refresh 중복 방지
동시 401 Single-flight / 무한 재시도 방지
로그아웃 / Health
SSE 연결 및 Cleanup / SSE Ticket 흐름
```

## 생성 파일

```
Dockerfile
.dockerignore
.github/workflows/frontend-ci.yml
.env.example
README.md
```

개별 Frontend 프로젝트에서는 최종 통합 `docker-compose.yml`을 생성하지 않는다.

## npm 스크립트

```json
{
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000",
    "lint": "eslint .",
    "type-check": "tsc --noEmit",
    "test": "vitest run"
  }
}
```

설치된 테스트 도구와 Next.js 버전에 맞게 명령어를 조정하되 동일한 검증 목적을 유지한다.

## 최종 검증

```bash
npm ci
npm run lint
npm run type-check
npm run test
npm run build
```

실패하면 원인 수정 후 재실행.

## 필수 환경변수

```
NEXT_PUBLIC_API_BASE_URL
API_INTERNAL_BASE_URL
```
