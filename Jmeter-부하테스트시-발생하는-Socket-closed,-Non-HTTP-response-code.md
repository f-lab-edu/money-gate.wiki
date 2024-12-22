# 문제상황
부하 테스트를 Jmeter로 하는 도중 3가지의 오류를 접하게 됐습니다.  
1. Socket closed   
<img width="400" alt="image" src="https://github.com/user-attachments/assets/3c4d7d42-855e-48ea-8a5a-65bd957f442b">  

2. Non Http response code   
<img width="400" alt="image" src="https://github.com/user-attachments/assets/07a844c6-258d-44a5-ba4d-5843cf31247f">   

3. Connection reset by peer   
<img width="400" alt="image" src="https://github.com/user-attachments/assets/796664bf-7cdb-46c4-acfd-f48f2889c819">  

### 1. Socket closed  
**원인** : 서버 과부하로 Connection을 유지할 수 없다고 판단하여 서버측에서 강제로 닫습니다.   
**위치** : TCP 계층에서 소켓이 닫혔다는 메시지가 발생합니다.   
**상황** : 서버 자원(스레드, 메모리, 네트워크 포트 등)이 부족하여 더 이상 연결을 처리할 수 없을 때 발생합니다. 또는 Keep-Alive 타임아웃 설정이 없거나 잘못된 경우 발생할 수 있습니다.   

### 2. Non HTTP response code
**원인** : Connection은 성공했으나 대기시간 초과로 HTTP응답을 받지 못한경우입니다.  
**위치** : Application 계층에서 서버가 응답을 보내지 않았습니다.  
**상황** : 응답시간 초과로 인해 발생합니다. 또는 클라이언트의 네트워크 불안정인경우 발생합니다.  

### 3. Connection reset by peer  
앞서 발생한 1,2번 오류는 서버 과부하로인한 문제입니다. 하지만 3번 오류는 DB의 커넥션풀을 초과한 경우 Connection을 맺지못하여 발생합니다. 이 경우에는 DB 커넥션 수를 늘려주어야 합니다. 트랜잭션 처리 지연, 네트워크 오류가 원인이 되기도 합니다.    

# 결론
- **Socket closed / Non HTTP response code**: 서버 부하의 지표로 간주하고, Scale Out(서버 추가 배포)을 통해 대응하면 됩니다.  
- **Connection reset by peer**: DB Connection Pool의 적정성을 점검하거나 DB Scale Up(스펙 증설)을 고려해야 합니다. 쿼리 최적화와 트랜잭션 처리 속도 점검도 병행해야 합니다.  

---

### 회고  
처음 이 문제를 접했을 때에는 [JMeterSocketClosed이슈글](https://cwiki.apache.org/confluence/display/jmeter/JMeterSocketClosed) 을 보고 설정값을 바꿔 줘야 겠다고 생각했습니다. Retry 옵션과 StaleCheck 옵션을 Disabled 시켰기 때문에 오류 발생한다고 돼 있어서 의문을 가지게 됐습니다. Retry를 원래 해야 하는건가? 그리고 캐시 유효성 검사는 오류의 원인이 되나? 우선 캐시 유효성검사는 요청을 지연시키는 것 밖에 문제를 안일으키기 때문에 JMeter에서 사용하는 옵션을 그대로 두기로 했습니다. 그리고 Retry 옵션에 대해서는 클라이언트가 책임을 져야 하는 것이지 부하테스트시 JMeter가 하는게 아니라고 판단하여 2가지 옵션모두 Disable을 유지했습니다. 1번 2번 오류의 발생은 건강한 오류라고 생각했고 이를 바탕으로 스케일 조정을 해야 한다고 생각했습니다.  


