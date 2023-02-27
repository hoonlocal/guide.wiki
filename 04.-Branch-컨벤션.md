## 목차

1. [브랜치 네이밍 규칙](#브랜치-네이밍-규칙)

## 브랜치 네이밍 규칙

**1) main branch**
+ `main` - 제품으로 출시될 수 있는 브랜치
  - 사용자에게 배포 가능한 상태만을 관리
  - 배포(release) 이력을 관리하기 위해 사용

**2) develop branch**
+ `develop` - 다음 출시 버전을 개발하는 브랜치
  - 기능 개발을 위해 브랜치들을 병합하기 위해 사용
  - 모든 기능이 추가되고 버그가 수정되어 배포 가능한 안정적인 상태라면 develop을 main으로 병합
  - 평소에는 이 브랜치 기반으로 개발 진행

**3) feature branch**
+ `feature` - 새로운 기능 개발 및 버그 수정이 필요할 때마다 develop 브랜치로부터 분기
  - ex) git checkout -b feature/login develop
  - 개발이 완료되면 develop 브랜치로 merge하여 다른 사람들과 공유
  - 더 이상 필요하지 않은 feature 브랜치는 삭제
+ feature/front/기능요약
  - ex) `feature/front/login`, `feature/back/login-api`
+ feature/front/{issue-number}-기능요약
  - ex) `feature/front/#77-login`, `feature/back/#77-login-api`
+ feature/기능요약 에서 기능요약 부분을 작성할때 띄어쓰기는 `-`를 이용하여 작성
  - ex) loginApi (X) / login-api(O)

**4) release branch**
+ `release` - 이번 출시 버전을 준비하는 브랜치
  - ex) `release-1.2`

**5) hotfix branch**
+ `hotfix` - 출시 버전에서 발생한 버그를 수정하는 브랜치
  - ex) `hotfix-1.2.1`