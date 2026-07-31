# PlanWith Git Conventions (Organization Default)

개별 리포에 `.github`을 복사하지 **않습니다**.

GitHub Organization에 **`.github`** 라는 이름의 리포 하나만 두면,
조직 내 모든 리포(자체 템플릿이 없는 경우)에 Issue / PR 템플릿이 **자동 적용**됩니다.

## 이 폴더 구조

| 경로 | 역할 |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | Feature / Bug / Refactor 이슈 템플릿 |
| `.github/PULL_REQUEST_TEMPLATE.md` | PR 템플릿 |
| `GIT_CONVENTION.md` | 브랜치·커밋·이슈·PR 규칙 전문 |
| `CONTRIBUTING.md` | 기여 가이드 |
| `coding-conventions/` | Backend / Frontend 코드 작성 규칙 전문 |
| `cursor/rules/` | Cursor Agent용 규칙 (워크스페이스에 복사) |

## 조직에 한 번만 올리기

GitHub에 `spharos-3team/.github` 리포를 만들고, 이 폴더 내용을 푸시합니다.

이후 `planwith_gateway`, `planwith_discovery`, 앞으로 만드는 리포 모두  
각자 `.github` 없이도 조직 기본 이슈/PR 템플릿을 사용합니다.

## Coding Conventions + Cursor 규칙 (팀 공유)

다른 개발자 PC에서도 동일한 AI/코드 규칙을 쓰려면:

1. 이 리포를 clone 하거나 최신 `main`을 pull 한다.
2. 워크스페이스(여러 서비스 리포를 모아 둔 루트)에 다음을 맞춘다.

```powershell
# 예: 워크스페이스 루트가 C:\Project\PLAN&WITH 인 경우
cd C:\Project\PLAN&WITH

# 코드 작성 규칙 문서
Copy-Item -Recurse -Force .\git-conventions\coding-conventions .\coding-conventions

# Cursor 자동 적용 규칙
New-Item -ItemType Directory -Force -Path .\.cursor\rules | Out-Null
Copy-Item -Force .\git-conventions\cursor\rules\*.mdc .\.cursor\rules\
```

3. Cursor를 다시 열거나 새 Agent 채팅을 시작한다. (`alwaysApply` 규칙이 자동 포함됨)

문서 진입점: [`coding-conventions/README.md`](./coding-conventions/README.md)  
요청 전 체크리스트: [`coding-conventions/프로젝트 코드 작성 규칙.txt`](./coding-conventions/프로젝트%20코드%20작성%20규칙.txt)

## Cursor (로컬)

워크스페이스 `.cursor/rules/*.mdc` 가 브랜치·커밋·Backend·Frontend 규칙을 AI에도 적용합니다.
(서비스 리포에 `.github`을 복사하는 것과 무관)
