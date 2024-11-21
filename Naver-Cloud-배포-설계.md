![image](https://github.com/user-attachments/assets/c6d92b5d-74c8-4fbb-b914-5ee85ae9138a)

# 1. VPC와 CIDR 대역
VPC(Virtual Private Cloud)는 Virtual Private Cloud의 약자로, 간단히 말해 클라우드 상에서 특정 프로젝트가 구동될 가상의 네트워크 영역입니다.  
VPC를 설정할 때 가장 먼저 해야 할 일은 CIDR(Classless Inter-Domain Routing) 대역을 정하는 것입니다.  
CIDR 대역은 VPC 내부에서 생성되는 서브넷 및 인스턴스들이 사용할 IP 주소 범위를 결정하므로, 매우 중요합니다.  

[CIDR 대역]
IP address range | IP size | 서브넷 마스크
--- | --- | ---
10.0.0.0~10.255.255.255 | 16,777,216 | 255.0.0.0
172.16.0.0~172.31.255.255 | 1,048,57 | 255.255.0.0
192.168.0.0~192.168.255.255 | 65536 | 255.255.255.0

### CIDR 대역 선택
해당 프로젝트는 사용할 IP 주소 수가 많지 않으므로, 가장 작은 범위인 `192.168.0.0/16` 대역을 사용합니다.  
**선택 이유**:
- 너무 많은 IP 대역이 유효하면 IP 규칙을 정하기가 복잡할 수 있습니다.  
- `192.168.0.0/16`은 적당히 작은 대역을 제공하며, 향후 확장이 필요한 경우 VPC 간의 피어링(VPC Peering) 등으로 확장이 가능합니다.

### 서브넷 설정  
- CIDR 대역을 서브넷별로 나누어 `192.168.x.0/24` 대역을 사용할 예정입니다.  
- 서브넷당 최대 250개의 인스턴스가 생성 가능한 환경을 구성합니다.
(1.네트워크주소, 2.VPC Router 내부라우팅용, 3.DNS, 4.Future use 미래예약, 5.Broadcast 의 용도로 5개가 사용되어집니다.)  

# 2. Subnet
프로젝트의 네트워크 보안과 관리 효율성을 위해 Public Subnet과 Private Subnet으로 나눕니다.
### Private Subnet
- 목적: 외부에 노출되면 안 되는 서비스 배치.
- 배치 대상: DB 서버, Application 서버.
- 특징: 인터넷 게이트웨이를 통한 외부 통신이 차단되어 보안이 강화됨.
### Public Subnet
- 목적: 외부에서 접근이 필요한 서비스 배치.
- 배치 대상: Jenkins, Pinpoint, Grafana 서버.
- 특징: Access Control Group(ACG)을 활용해 등록된 IP에서만 접근 가능하도록 제어. 허용되지 않은 IP의 접속은 차단하여 보안 유지.

