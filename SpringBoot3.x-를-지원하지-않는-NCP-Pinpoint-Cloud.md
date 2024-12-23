# 배경
NCP에서는 Naver에서 개발한 Pinpoint 라는 모니터링 툴을 제공합니다. 클라우드로 제공하고 있기도해서 인프라를 구성하고 있는 환경에 빠르게 적용할 수 있을 것이라 생각하고 적용을 해 보았습니다. 당연히 SpringBoot 3.X 를 지원할 것이라고 생각하고 2.3.3버전의 에이전트를 서버에 설치했었는데 로그상 핀포인트 구성에 실패한게 떠서 확인해 보니 버전 문제였습니다.  
[Pinpoint 2.5.1에서 SpringBoot3를 지원](https://github.com/pinpoint-apm/pinpoint/releases/tag/v2.5.1)  

<img width="600" alt="image" src="https://github.com/user-attachments/assets/464e24d6-0018-4fe7-8848-d5945a0abc4d">   

이렇게 문의로 버전문제임을 확인하였습니다. 다른 조건을 변경시키면 3.X와 호환 시킬 수 있지 않을까 생각했지만 역시 공식적으로 지원하는 짝을 잘 맞추는게 중요하다 생각해 방향을 틀었습니다.  

# 해결방법
Docker로 직접 Pinpoint 서버를 띄워야겠다고 생각해 SpringBoot 3.4와 호환이 되는 [Pinpoint 2.5.3 Docker Container](https://github.com/pinpoint-apm/pinpoint-docker?tab=readme-ov-file#monitoring-your-application)로 서버를 띄웠습니다. 각 애플리케이션 서버에는 2.5.3에 해당하는 에이전트를 다운받는 로직을 initScript에 작성하고 애플리케이션 서버 실행시 pinpoint가 실행될 수 있게 설정했습니다.  
Pinpoint 3.0.1이 최신이어서 해당 버전으로 직접 띄워보았으나 이미지가 깨지는 이슈가 있어서 Docker Container로 제공하는 2.5.3버전을 쓰게 됐습니다.  