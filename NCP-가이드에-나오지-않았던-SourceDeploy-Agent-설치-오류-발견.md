# 배경
NCP SourceDeploy 제품으로 오토스케일링 및 애플리케이션 배포를 계획했습니다. [SourceDeploy 가이드라인](https://guide.ncloud-docs.com/docs/devtools-devtools-4-4)에 나오는 것처럼 init script를 만들고 배포를 진행했는데 아래와 같은 로그를 확인했습니다.  
``` bash
root@agent-test-server:~# wget Agent https://sourcedeploy-agent.apigw.ntruss.com/agent/vpc/download/install
--2024-11-01 13:20:16-- http://agent/
Resolving agent (agent)... failed: Temporary failure in name resolution.
wget: unable to resolve host address ‘agent’
--2024-11-01 13:20:16-- https://sourcedeploy-agent.apigw.ntruss.com/agent/vpc/download/install
Resolving sourcedeploy-agent.apigw.ntruss.com (sourcedeploy-agent.apigw.ntruss.com)... 169.254.85.240
Connecting to sourcedeploy-agent.apigw.ntruss.com (sourcedeploy-agent.apigw.ntruss.com)|169.254.85.240|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 4333 (4.2K) [application/x-install-instructions]
Saving to: ‘install’

install 100%[=====================================================================>] 4.23K --.-KB/s in 0s

2024-11-01 13:20:16 (2.71 GB/s) - ‘install’ saved [4333/4333]

FINISHED --2024-11-01 13:20:16--
Total wall clock time: 0.02s
Downloaded: 1 files, 4.2K in 0s (2.71 GB/s)
root@agent-test-server:~# cat /opt/NCP_AUTH_KEY
NCP_ACCESS_KEY= ***************
NCP_SECRET_KEY=*******************************
root@agent-test-server:~# ./install
-bash: ./install: Permission denied
root@agent-test-server:~# chmod 755 install
root@agent-test-server:~# ./install
[Check Python Version] => Python 2.6+ needed. install python
[Install Python] => - ERROR : python install failed...
```

기존에 제공해오던 SourceDeploy agent에서는 Python 2.6 이상이 필요한 것으로 보였고 서버 애플리케이션으로 사용할 NCP의 Ubuntu OS의 인스턴스에는 Python 2.6이상이 없었던 것으로 보였습니다.

# 해결
**NCP 지원부서에 문의**  
  
![image](https://github.com/user-attachments/assets/aeecf0b4-2c47-4874-a293-0cd8f5c45086)  

위와 같이 한번 더 확인을 한 후 init script에 python2 설치를 추가했습니다. 이후에는 잘 해결됐습니다. Agent Install 스크립트에서 자동으로 Python 설치가 이뤄져야 했지만 오류가 있었나 봅니다. 이 후에 NCP에서 python 버전을 올리고 고객들에게도 python3 설치를 해야 SourceDeploy Agent가 동작 가능함을 알리게 됐습니다.

# NCP사 대응
![image](https://github.com/user-attachments/assets/bbfc13d0-14a9-4444-a5db-c217308054bc)
