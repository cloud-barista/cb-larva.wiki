
Cloud-Barista에서는 Guest OS (VM Image) 지원 범위를 점차 확대해나갈 전망입니다.
이에, 각 OS에 cb-network agent 배치 가능한지, 정상적으로 동작하는지 테스트를 진행하고자 합니다.

**cb-network agent는 Multi-Cloud Infra Service (MCIS)의 VM 상에 배치되기 때문에 Guest OS 변경과 직접적인 연관성이 있습니다.**

아래는 테스트 결과를 나타냅니다. (지속 업데이트 예정)

## OS tested for cb-network agent

| Available |      OS      | Base distro. |     Arch.     |
|:---------:|:------------:|:------------:|:-------------:|
|     O     | Ubuntu 18.04 |    Debian    | AMD64(x86_64) |
|     O     | Ubuntu 20.04 |    Debian    | AMD64(x86_64) |
|     O     | Ubuntu 22.04 |    Debian    | AMD64(x86_64) |
|     O     |   Debian 10  |    Debian    | AMD64(x86_64) |
|     O     |   Debian 11  |    Debian    | AMD64(x86_64) |
|     O     |  Rocky Linux |    RedHat    | AMD64(x86_64) |


## Recommended for cb-network controller, service, and admin-web
실행 및 테스트를 위한 추천 환경(GHCR에 Container image 배포 예정):
- OS: Ubuntu 20.04+
- Go 1.19+
