# HicariCP
고성능 `JDBC Connection Pool` 라이브러리.  
데이터베이스와 애플리케이션 간의 연결을 효율적으로 관리하여 성능을 향상시키는 역할을 합니다.  

```yml
    hikari:
      connection-timeout: 30000
      idle-timeout: 60000
      max-lifetime: 58000
      data-source-properties:
        socketTimeout: 15000
      maximum-pool-size: 5
```

- **connection-timeout** : DB 커넥션을 얻기위한 대기시간
- **idle-timeout** : 유휴상태의 커넥션이 커넥션풀에서 제거되기까지의 시간  
(네트워크나 db 장애로 커넥션이 끊어졌으나 유휴커넥션으로 오래 잡혀있는경우 애플리케이션 오류로 이어질 수 있으므로 적절한시기에 새로 생성해줘야 합니다.)  
- **max-lifetime** : 활성화된 커넥션이 커넥션 풀에서 제거되기까지의 시간  
- **socketTimeout** : DB와의 소켓 연결에서 데이터를 읽을 때 타임아웃을 정의하는 것으로, DB가 응답을 주지 않는 경우 일정 시간이 지나면 자동으로 연결을 끊습니다.  

`idle-timeout > max-lifetime` 으로 설정한 이유는 유휴 커넥션을 장기간 유지하면서, 필요한 커넥션을 자주 재사용하기 위해서 입니다.  
만약 트래픽이 높아진 경우 `idle-timeout < max-lifetime`전략을 적용하여 유휴 상태의 커넥션을 최소화하고, 건강한 커넥션을 유지하여 커넥션 풀의 안정성을 높입니다.  

## 적정 `maximum-pool-size` 설정

### 1. 설정 기준: HikariCP의 `maximumPoolSize`
HikariCP 공식 문서에 따르면, `minimumIdle` 값을 설정하지 않으면 자동으로 `maximumPoolSize` 값을 따릅니다.  
이로 인해 **안정적인 Connection 관리**를 위해 `maximumPoolSize`만 설정하는 것을 권장합니다.  
🔗 [HikariCP의 `maximumPoolSize` 설명](https://github.com/brettwooldridge/HikariCP?tab=readme-ov-file#frequently-used:~:text=%F0%9F%94%A2-,maximumPoolSize,-This%20property%20controls)

---

### 2. 풀 사이즈가 과도하게 클 때의 문제점
풀 사이즈를 필요 이상으로 크게 설정하면, 다음과 같은 문제가 발생할 수 있습니다:
- **대기열 작업으로 인한 성능 저하**  
  - Connection Pool이 과도하게 크면, DB리소스를 소모하여 다른 인스턴스에서 커넥션을 얻지 못할 수 있습니다.  
  - 너무 적다면 커넥션을 얻지못한 스레드들이 대기열에서 기다려야 합니다.  
🔗 [적정한 풀 크기를 유지해야 한다는 HikariCP 문서](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)

---

### 3. 적정 `maximumPoolSize` 계산 공식
**데드락(deadlock)을 방지하는 커넥션 수 계산 공식**은 다음과 같습니다:  
`PoolSize = Tn × (Cm - 1) + 1`  
- **Tn**: 애플리케이션의 최대 스레드 수 (톰캣 기준: `200 threads`)  
- **Cm**: 하나의 작업에서 동시에 발생하는 최대 Connection 수 (예: AutoIncrement 확인 + 트랜잭션 처리: `2 connections`)  

---

### 4. 실제 인프라에서의 예시
현재 인프라는 다음과 같습니다:
- **톰캣 스레드 수(Tn)**: 200  
- **작업 당 최대 동시 커넥션(Cm)**: 2  

따라서 계산 결과:
`PoolSize = 200 × (2 - 1) + 1 = 201`  
이 값은 데드락을 피하면서 최소한의 커넥션 풀 사이즈입니다.  

cf) 우아한 기술 블로그에서 서술한 내용.  
https://techblog.woowahan.com/2663/  
최소 풀사이즈가 아닌 안정적인 풀사이즈에 대한 연구를 진행하셔서  
`PoolSize = Tn × (Cm - 1) + Tn/2`  
의 공식을 제안하였습니다.  

이에 실험을 해봤습니다.  

## 실험
**공통조건**  
- Instance Spec : 2Core CPU 4GB Ram   
- Count : 1  
- Tomcat Thread : 200  
- DB의 최대 PoolSize : 3000  
- 시나리오 : 800명의 유저가 동시에 뉴스피드를 60회연속 요청.  

테스트 ID | 인스턴스 스펙 | MaxiumPoolSize | Average Latency | 95% Latency | 최대 Latency | 비고
-- | -- | -- | -- | -- | -- | --
T1 | 2Core 4GB RAM | 10 | 338ms | 541ms | 92272ms |
T2 | 2Core 4GB RAM | 100 | 227ms | 344ms | 72238ms |
T3 | 2Core 8GB RAM | 150 | 251ms | 262ms | 7629ms |
T4 | 2Core 8GB RAM | 201 | 218ms | 243ms | 61748ms |
T5 | 2Core 8GB RAM | 250 | 253ms | 234ms | 74620ms |
T6 | 2Core 8GB RAM | 300 | 218ms | 265ms | 75062ms |
T7 | 2Core 8GB RAM | 350 | 214ms | 244ms | 75005ms |

<details>
<summary> <h2>상세 결과</h2> </summary>

MaximumPoolSize : 10  
![image](https://github.com/user-attachments/assets/5fd71cbb-efa9-4a00-a090-3cfd6ccb9800)

---

MaximumPoolSize : 100  
![image](https://github.com/user-attachments/assets/981125cb-00f0-4f36-a736-677110408e80)

---

MaximumPoolSize : 150
![image](https://github.com/user-attachments/assets/41e8d4b8-f55b-449b-bdff-75978fa537cb)

---

MaximumPoolSize : 201
![image](https://github.com/user-attachments/assets/ba4d6c5f-bfac-48ef-9ce2-ee824947e81b)

---

MaximumPoolSize : 250
![image](https://github.com/user-attachments/assets/92f2436b-170b-4a12-9d8b-1cb5d94bd6da)

---

MaximumPoolSize : 300
![image](https://github.com/user-attachments/assets/6868a027-0553-4ee5-8e46-f167a4ba3eff)

---

MaximumPoolSize : 350
![image](https://github.com/user-attachments/assets/5e384652-f732-4774-ab1d-edf624121931)


</details>

---

### 5. 결론
`maximumPoolSize=201`  
- 과도한 풀 사이즈로 인한 성능 저하를 방지하면서도 데드락 위험 없이 안정적으로 동작할 수 있는 최소한의 커넥션 수는 201개 입니다. 100개 이상의 커넥션 풀이 존재하는 경우부터 유의미한 차이가 발생한 것은 없습니다. 하지만 안정적인 성능을 보장하기 위해서 201개의 커넥션풀사이즈를 선택하도록 합니다.
