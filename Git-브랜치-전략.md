# Git 브랜치 전략

## main
- 실제 배포하고 운영중인 브랜치

## release
- 배포하기 전 검증하는 브랜치

## develop
- 프론트, 백엔드 구현된 기능을 합치는 브랜치

## feature
- 기능 구현 브랜치

### push 전 해야 하는 일
- `git pull --rebase origin develop`
  - conflict이 발생하면 해결하고 push 한다.
  - conflict난 커밋의 담당자와 함께 conflict을 해결한다.
