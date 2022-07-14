# 📝 Git 브랜치 전략

## ⭐️ 규칙
1. issue 또는 추가 기능 구현 사항이 있을 땐 github project에 카드를 만든다.
2. 카드를 가지고 구현할 땐 꼭 누가 하고 있는지 assigned를 한다.
3. merge는 모든 팀원에게 알리고 동의를 구한다.
4. 다른 팀원의 issue가 develop에 merge되면 pull하고 자신의 feature 브랜치를 rebase한다.
5. push 하기 전 꼭 develop에 rebase한다.

## 브랜치 종류

### main
- 실제 배포하고 운영중인 브랜치

### release
- 배포하기 전 검증하는 브랜치

### develop
- 프론트, 백엔드 구현된 기능을 합치는 브랜치

### feature
- 기능 구현 브랜치

