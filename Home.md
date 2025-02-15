Welcome to the dongnezip-client wiki!

## 깃 브랜치 전략


단순화된 Git Flow 방식을 따릅니다. 브랜치 구조를 간결하게 유지하여 빠른 개발, 배포, 협업을 효율적으로 진행할 수 있습니다.

예시 : `feature/login` `feature/user-profile`

| 브랜치명      | 사용 목적                        |
|--------------|---------------------------------|
| `main`       | 배포 가능한 최종 코드 유지        |
| `develop`    | 개발 중인 코드 통합               |
| `feature/*`  | 새로운 기능 개발                  |
| `hotfix/*`   | 운영 중 긴급 버그 수정             |