# PlanWith Backend Coding Rules

Cursor에 Backend 작업(생성·수정·테스트)을 요청할 때 이 문서를 따른다.
요약: `coding-conventions/프로젝트 코드 작성 규칙.txt`

## 기본 설정

```
프로젝트명: planwith-backend
패키지: com.planwith.backend
spring.application.name: planwith-backend
Java: 21
Spring Boot: 4.0.7
Spring Cloud: 2025.1.2
빌드: Gradle Groovy DSL
웹 방식: Spring MVC
포트: 8080
API Prefix: /api/v1
저장 시간대: UTC
```

- Spring WebFlux를 추가하지 않는다.
- SSE는 Spring MVC의 `SseEmitter`로 구현한다.
- 설명만 하지 말고 실제 파일을 생성·수정하고 테스트와 빌드까지 실행한다.
- 기존 프로젝트가 있으면 덮어쓰지 말고 기존 구조와 설정을 분석한 후 필요한 부분만 수정한다.

## 의존성

추가:

```
Spring Web
Validation
Spring Data JPA
MySQL Driver
Spring Data MongoDB
Spring Data Redis
Spring Kafka
Spring Cloud Netflix Eureka Client
Actuator
Spring Security Crypto
Spring Security OAuth2 JOSE
Lombok
H2
JUnit 5
Mockito
ArchUnit
Testcontainers
```

Gateway와 중복되어 Backend에 추가하지 않음:

```
OAuth2 Resource Server
JWT 인증 Filter
Access Token 검증 Filter
URL 접근 제어용 SecurityFilterChain
Gateway와 동일한 CORS 설정
```

Backend는 비밀번호 암호화와 JWT 발급을 위해 Spring Security Crypto 및 OAuth2 JOSE만 사용한다.

## Eureka Client

```
Backend Service ID: planwith-backend
Discovery Service ID: planwith-discovery
```

환경변수:

```
EUREKA_DEFAULT_ZONE=http://discovery:8761/eureka/
EUREKA_CLIENT_ENABLED=true
EUREKA_INSTANCE_ID=
```

기본 설정:

```yaml
eureka:
  client:
    enabled: ${EUREKA_CLIENT_ENABLED:true}
    register-with-eureka: true
    fetch-registry: true
    serviceUrl:
      defaultZone: "${EUREKA_DEFAULT_ZONE:http://discovery:8761/eureka/}"
```

- Test Profile에서는 Eureka를 비활성화한다.
- 현재 Backend가 다른 마이크로서비스를 직접 호출하지 않으므로 OpenFeign을 추가하지 않는다.

## 아키텍처

헥사고날: `adapter → application → domain`

```
domain
├── auth
├── system
├── user
├── plan
├── payment
└── realtime

application
├── auth
├── system
├── user
├── plan
├── payment
└── realtime

adapter
├── in
│   ├── web
│   ├── gateway
│   └── kafka
└── out
    ├── persistence
    ├── redis
    ├── kafka
    └── security
```

Domain 계층은 다음에 의존하지 않는다:

```
Spring / Spring MVC / Spring Data JPA / Hibernate / MongoDB / Redis / Kafka / Eureka
```

- JPA Entity와 Domain Model을 분리한다.
- Controller가 Repository를 직접 호출하지 않는다.

## MSA 서비스 경계

현재는 `planwith-backend` 단일 서비스로 시작하되 도메인별 경계를 유지한다.

향후 분리 가능: `auth-service` / `user-service` / `plan-service` / `payment-service` / `realtime-service`

원칙:

```
도메인 간 순환 의존 금지
다른 도메인의 Repository 직접 호출 금지
Application Port 또는 명시적인 Domain API 사용
서비스 분리 이후 다른 서비스의 DB 직접 조회 금지
서비스별 데이터 소유권 유지
서비스 간 계약은 API 또는 Event 사용
분산 DB 트랜잭션 사용 금지
```

현재 단계에서는 물리적으로 서비스를 분리하지 않는다.

## 공통 API 응답

```
ApiResponse<T>
├── success
├── data
├── error
│   ├── code
│   ├── message
│   └── fieldErrors
└── timestamp
```

`@RestControllerAdvice`로 Validation / 잘못된 요청 / 비즈니스 예외 / 인증 오류 / 리소스 없음 / 서버 내부 오류를 처리한다.
JPA Entity를 API 응답으로 직접 반환하지 않는다.

## 인증 책임

Backend:

```
회원가입 / 로그인 검증 / 비밀번호 해시
Access Token 발급 / Refresh Token 발급 / Refresh Token Rotation
로그아웃 / 전체 로그아웃 / JWKS 제공
```

Gateway:

```
Access Token 검증 / URL 접근 제어 / Role 및 Scope 검증 / 사용자 Context 전달
```

### 비밀번호

`PasswordEncoderFactories.createDelegatingPasswordEncoder()` 사용.
평문 비밀번호를 저장하거나 로그에 출력하지 않는다.

### Access Token

```
알고리즘: RS256
Encoder: NimbusJwtEncoder
서명: RSA Private Key
검증: JWKS Public Key
JWT Header: kid
```

필수 Claim: `iss` `sub` `aud` `iat` `nbf` `exp` `jti` `roles` `scope` `session_id`

환경변수:

```
JWT_ISSUER=
JWT_AUDIENCE=planwith-api
JWT_KEY_ID=
JWT_PRIVATE_KEY_PATH=
JWT_PUBLIC_KEY_PATH=
JWT_ACCESS_TOKEN_TTL=15m
JWT_REFRESH_TOKEN_TTL=14d
```

여러 Backend 인스턴스는 동일한 환경별 RSA Key Set을 공유해야 한다.

### Refresh Token

```
JWT가 아닌 SecureRandom 기반 문자열
원문 저장 금지 → 해시만 Redis
Rotation / Token Family / 재사용 감지 → 재사용 시 Family 전체 폐기
HttpOnly Cookie 전달
```

Cookie:

```
HttpOnly=true
Secure=프로파일별 설정
SameSite=Lax
Path=/api/v1/auth
```

환경변수:

```
REFRESH_COOKIE_SECURE=false
REFRESH_COOKIE_SAME_SITE=Lax
REFRESH_COOKIE_DOMAIN=
REFRESH_COOKIE_PATH=/api/v1/auth
```

Refresh Token을 JSON 응답, URL, 로그 또는 Kafka Event에 포함하지 않는다.

### 인증 API

```
POST /api/v1/auth/signup
POST /api/v1/auth/login
POST /api/v1/auth/refresh
POST /api/v1/auth/logout
POST /api/v1/auth/logout-all
GET  /oauth2/jwks
```

로그인과 Refresh는 동일 응답:

```json
{
  "tokenType": "Bearer",
  "accessToken": "JWT",
  "accessTokenExpiresIn": 900,
  "user": {
    "userId": "사용자 UUID",
    "roles": ["USER"],
    "scopes": ["profile:read", "plan:read"]
  }
}
```

Refresh Token은 Cookie로만 전달한다.
JWKS(`GET /oauth2/jwks`)는 Public Key만 반환한다.

## Gateway Trust / Context

Header 검증: `X-Gateway-Internal-Token`

검사 제외:

```
/oauth2/jwks
/actuator/health
/actuator/health/liveness
/actuator/health/readiness
```

환경변수:

```
GATEWAY_INTERNAL_TOKEN=
GATEWAY_TRUST_CHECK_ENABLED=true
```

운영에서는 Trust 검사 활성화. `local-direct`에서만 선택적 비활성화.

지원 Header:

```
X-Auth-User-Id
X-Auth-Roles
X-Auth-Scopes
X-Auth-Session-Id
X-Request-Id
X-Gateway-Internal-Token
```

구현: `AuthenticatedUserContext` / `GatewayAuthenticationContextResolver` / `GatewayTrustInterceptor`
Controller가 Header를 반복해서 직접 파싱하지 않는다.

## 데이터 저장소

### MySQL

사용자 / 권한 / 핵심 정형 데이터 / 트랜잭션 데이터  
`spring.jpa.open-in-view=false`

### MongoDB

유동·비정형 문서. 요구 없으면 연결 골격만. 불필요 Collection 금지.

### Redis

Refresh Token Session / 캐시 / 중복 요청 방지 / SSE Ticket / 짧은 TTL

Key Prefix:

```
auth:refresh:
auth:family:
sse:ticket:
idempotency:
cache:
```

### Kafka

Producer / Consumer / `EventEnvelope<T>` / 재시도·DLT·멱등성 확장 지점

```
EventEnvelope<T>
├── eventId
├── eventType
├── occurredAt
├── aggregateId
├── version
└── payload
```

Event에 포함 금지: Access/Refresh Token, 비밀번호·해시, Private Key, Gateway 내부 Token

## SSE

```
GET  /api/v1/stream/demo
POST /api/v1/stream/demo/publish
POST /api/v1/sse/tickets
GET  /api/v1/stream/user?ticket=...
```

이벤트: `connected` / `demo` / `heartbeat`  
공통: `SseEventPayload<T>` (`eventId`, `occurredAt`, `payload`)  
연결 종료·오류·타임아웃 시 `SseEmitter` 제거.  
Ticket은 Redis 짧은 TTL, 1회 사용 후 즉시 삭제.

## CORS / Actuator

- 기본·운영 프로파일에는 브라우저 CORS 미설정. 브라우저는 Gateway만 호출.
- Backend 직접 테스트는 `local-direct`에서만 CORS 활성화.

Actuator:

```
/actuator/health
/actuator/info
/actuator/health/liveness
/actuator/health/readiness
```

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
management:
  endpoint:
    health:
      probes:
        enabled: true
```

Liveness에 DB/Kafka 등 외부 인프라를 무조건 포함하지 않는다.

## 프로파일

```
application.yml
application-local.yml
application-local-direct.yml
application-test.yml
application-prod.yml
.env.example
```

## 테스트 (최소)

Docker/외부 인프라 없이 기본 테스트 통과:

```
Application Context
Test Profile Eureka 비활성화
공통 응답과 예외
ArchUnit 의존성 규칙 / Domain Framework 의존 금지
비밀번호 해시 / 로그인
JWT Claim과 kid / JWKS Private Key 미노출
Refresh Token Rotation / 재사용 감지
Gateway 내부 Token 검증 / Gateway 사용자 Context
로그인·Refresh 동일 응답
SSE 연결 및 Cleanup / SSE Ticket 1회 사용
```

Testcontainers는 별도 Integration Test Task로 분리한다.

## Docker / CI

생성 파일:

```
Dockerfile
.dockerignore
compose.dependencies.yml
.github/workflows/backend-ci.yml
.env.example
README.md
```

`compose.dependencies.yml`: MySQL / MongoDB / Redis / Kafka  
최종 통합 Compose는 만들지 않는다.

예정 통합 서비스명: `discovery` `gateway` `backend` `frontend` `mysql` `mongodb` `redis` `kafka`

## 최종 검증

```bash
./gradlew clean test
./gradlew clean build
docker compose -f compose.dependencies.yml config
```

실패하면 원인 수정 후 재실행.

## 필수 환경변수

```
EUREKA_DEFAULT_ZONE
EUREKA_INSTANCE_ID
JWT_ISSUER
JWT_AUDIENCE
JWT_KEY_ID
JWT_PRIVATE_KEY_PATH
JWT_PUBLIC_KEY_PATH
JWT_ACCESS_TOKEN_TTL
JWT_REFRESH_TOKEN_TTL
REFRESH_COOKIE_SECURE
REFRESH_COOKIE_SAME_SITE
REFRESH_COOKIE_DOMAIN
REFRESH_COOKIE_PATH
GATEWAY_INTERNAL_TOKEN
GATEWAY_TRUST_CHECK_ENABLED
```
