# Git Convention

PlanWith 팀 공통 Git 컨벤션입니다. 모든 리포지토리에 동일하게 적용합니다.

---

# 1. Branch Convention

## Branch Naming Rule

```
{type}/#{issue-number}-{description}
```

- 브랜치는 **작업 단위(Issue)별로 생성**
- 하나의 브랜치에서는 지정된 이슈에 해당되는 작업만 진행
- **`type`**: 작업 성격을 나타내는 접두사 (소문자)
- **`issue-number`**: 연관된 이슈 번호 (숫자)
- **`description`**: 작업 내용을 요약하는 소문자 단어 (단어 간 구분은 `-` 사용)

---

## Branch Naming Example

```
feat/#123-login-api
feat/#45-meeting-create
fix/#78-payment-error
refactor/#90-payment-service
docs/#101-api-document
```

---

## Branch Type

| **타입** | **목적** | **예시** |
| --- | --- | --- |
| **`feat`** | 신규 기능 개발 | `feat/#12-create-meeting` |
| **`fix`** | 일반적인 버그 수정 | `fix/#31-login-error` |
| **`hotfix`** | 운영 환경 긴급 장애 수정 | `hotfix/#99-payment-crash` |
| **`refactor`** | 코드 리팩토링 (기능 변화 없음) | `refactor/#42-payment-service` |
| **`docs`** | 문서 작성 및 수정 (API 명세서, README 등) | `docs/#101-api-spec` |
| **`chore`** | 설정 변경, 빌드, 라이브러리 추가 등 | `chore/#15-docker-setting` |
| **`test`** | 테스트 코드 작성 및 수정 | `test/#55-member-service` |
| **`release`** | 배포 전 최종 QA 및 준비 | `release/#2.0.0` |

---

# 2. Commit Convention

## Commit Rule

```
<type>: <subject>

<body>

<footer>
```

- `<body>` 및 `<footer>`는 필수 X
- 제목과 본문은 한 줄을 비워 분리
- 제목은 **50자 이내**, 명령조/명사형으로 간결하게 작성(끝에 마침표 금지)
- 본문은 **어떻게**보다 **무엇을, 왜** 변경했는지 설명
- 푸터(Footer)에는 연관된 이슈 번호를 기재

---

## Commit Example

```
feat: 모임 생성 기능 구현

- Meeting Entity 생성
- 모임 생성 Service 추가
- 생성 API Controller 구현

Closes #15
```

---

## Commit Type

| **Type** | **설명** |
| --- | --- |
| **`feat`** | 새로운 기능 추가 |
| **`fix`** | 버그 수정 |
| **`docs`** | 문서 수정 (README, Wiki 등) |
| **`style`** | 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음) |
| **`refactor`** | 코드 리팩토링 (기능 변경 없이 성능/구조 개선) |
| **`test`** | 테스트 코드 추가 또는 수정 |
| **`chore`** | 빌드 설정, 패키지 매니저, 라이브러리 추가 등 잡무 |
| **`design`** | CSS 등 UI 스타일 변경 |
| **`rename`** | 파일 또는 폴더명 수정/이동 |
| **`remove`** | 파일 삭제 |

---

## Commit Subject

- 50자 이내
- 현재형 사용
- 마침표 사용 금지
- 한글 가능

좋은 예:

```
feat: 모임 생성 API 구현
fix: 결제 승인 실패 오류 수정
refactor: PaymentService 책임 분리
```

나쁜 예:

```
수정함
완료
로그인 고침
update
```

---

## Commit Body

- 필요한 경우 작성
- 작성 기준(왜 변경했는지, 어떤 방식으로 변경했는지)

예:

```
feat: 모임 생성 API 구현

- 모임 생성 요청 DTO 추가
- 모임 저장 서비스 로직 구현
- 생성 후 호스트 자동 등록 처리
```

---

## Commit Footer

- Issue 연결 시 작성

예:

```
Closes #123
```

---

# 3. Issue Convention

> **모든 작업은 Issue 생성 후 진행**

## Issue Rule

```
[type] 작업 내용
```

---

## Issue Example

```
[Feature] 모임 생성 API 구현
[Bug] 결제 승인 실패 오류 수정
[Refactor] 회원 서비스 구조 개선
```

---

# 4. Pull Request Convention

## PR Rule

```
[type] 작업 내용 (#issue)
```

---

## PR Example

```
[Feat] 모임 생성 API 구현 (#15)
[Fix] 결제 오류 수정 (#32)
```
