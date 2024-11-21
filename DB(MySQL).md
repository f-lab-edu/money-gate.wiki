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
```

- **connection-timeout** : DB 커넥션을 얻기위한 대기시간
- **idle-timeout** : 유휴상태의 커넥션이 커넥션풀에서 제거되기까지의 시간  
(네트워크나 db 장애로 커넥션이 끊어졌으나 유휴커넥션으로 오래 잡혀있는경우 애플리케이션 오류로 이어질 수 있으므로 적절한시기에 새로 생성해줘야 합니다.)  
- **max-lifetime** : 활성화된 커넥션이 커넥션 풀에서 제거되기까지의 시간  
- **socketTimeout** : DB와의 소켓 연결에서 데이터를 읽을 때 타임아웃을 정의하는 것으로, DB가 응답을 주지 않는 경우 일정 시간이 지나면 자동으로 연결을 끊습니다.  

`idle-timeout > max-lifetime` 으로 설정한 이유는 유휴 커넥션을 장기간 유지하면서, 필요한 커넥션을 자주 재사용하기 위해서 입니다.  
만약 트래픽이 높아진 경우 `idle-timeout < max-lifetime`전략을 적용하여 유휴 상태의 커넥션을 최소화하고, 건강한 커넥션을 유지하여 커넥션 풀의 안정성을 높입니다.  
