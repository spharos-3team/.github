# Contributing

이 저장소는 PlanWith 팀 **Git Convention**을 따릅니다.

자세한 규칙은 [`GIT_CONVENTION.md`](./GIT_CONVENTION.md)를 참고하세요.

## 작업 순서

1. Issue 생성 (`[Feature]`, `[Bug]`, `[Refactor]` 등)
2. 브랜치 생성: `{type}/#{issue-number}-{description}`
3. 커밋: `<type>: <subject>`
4. PR 생성: `[type] 작업 내용 (#issue)`

## 빠른 예시

```bash
# 브랜치
git checkout -b feat/#15-meeting-create

# 커밋
git commit -m "$(cat <<'EOF'
feat: 모임 생성 API 구현

- 모임 생성 요청 DTO 추가
- 모임 저장 서비스 로직 구현

Closes #15
EOF
)"
```
