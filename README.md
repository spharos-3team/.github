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

## 조직에 한 번만 올리기

GitHub에 `spharos-3team/.github` 리포를 만들고, 이 폴더 내용을 푸시합니다.

```powershell
cd git-conventions
git init
git add .
git commit -m "docs: PlanWith Git Convention 조직 기본 템플릿 추가"
git branch -M main
git remote add origin https://github.com/spharos-3team/.github.git
git push -u origin main
```

이후 `planwith_gateway`, `planwith_discovery`, 앞으로 만드는 리포 모두  
각자 `.github` 없이도 조직 기본 이슈/PR 템플릿을 사용합니다.

## Cursor

워크스페이스 `.cursor/rules/git-convention.mdc` 가 브랜치·커밋 네이밍을 AI에도 적용합니다.
(리포 파일 복사와 무관)
