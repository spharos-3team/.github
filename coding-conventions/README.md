# PlanWith Coding Conventions

Cursor Agent가 Backend/Frontend 작업을 할 때 따르는 코드 작성 규칙입니다.
조직 리포: `spharos-3team/.github` → `coding-conventions/`, `cursor/rules/`

## 문서

| 파일 | 용도 |
|------|------|
| [프로젝트 코드 작성 규칙.txt](./프로젝트%20코드%20작성%20규칙.txt) | 요청 전 체크리스트·공통 요약 |
| [BACKEND_CODING_RULES.md](./BACKEND_CODING_RULES.md) | Spring Boot Backend 전문 |
| [FRONTEND_CODING_RULES.md](./FRONTEND_CODING_RULES.md) | Next.js Frontend 전문 |

## Cursor 자동 적용

이 리포의 `cursor/rules/` 를 워크스페이스 `.cursor/rules/` 로 복사한다.

| 규칙 | 적용 |
|------|------|
| `project-coding.mdc` | 항상 (`alwaysApply`) |
| `backend-coding.mdc` | 항상 + backend 관련 파일 glob |
| `frontend-coding.mdc` | 항상 + frontend 관련 파일 glob |
| `git-convention.mdc` | 항상 |

## 관련

- Git: [`../GIT_CONVENTION.md`](../GIT_CONVENTION.md)
