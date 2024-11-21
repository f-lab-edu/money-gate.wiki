# `maxThreads` 설정이 중요한 이유  
Tomcat의 maxThreads는 서버가 동시에 처리할 수 있는 요청의 최대 개수를 정의하며, 성능과 안정성에 큰 영향을 미칩니다.

- 서버 자원 한계 고려:  
CPU와 메모리 자원이 제한적이기 때문에, maxThreads 값을 적절히 설정하지 않으면 과도한 리소스 사용으로 성능 저하나 서비스 중단이 발생할 수 있습니다.

- 컨텍스트 스위칭 비용:  
너무 많은 스레드를 설정하면 CPU가 스레드 간 전환(Context Switching)을 처리하는 데 많은 시간을 소모하여 오히려 성능이 저하됩니다.

- 메모리 효율성:  
각 스레드가 메모리를 사용하므로, 설정값이 지나치게 크면 메모리 부족이 발생할 수 있습니다.

# 설정값
2-Core CPU, 4GB RAM 기준으로 설정한 톰캣 스레드 설정값입니다.  
```
server:
  port: 8080
  tomcat:
    threads:
      max: 200
    accept-count: 50
```

# JMeter 활용한 테스트과정
- 동시 요청 수: 100, 200, 500개의 스레드 사용
- 평가 기준: 요청 완료 시간 및 서버의 안정성


### <동시요청 1000개의 `/newsfeed?size=5` 조회요청 처리에 따른 Tomcat max threads 사이즈별 결과>

maxThreads 수 | 1000개당 완료 시간 (평균) 
-- | -- 
100 | 1.5s
200 | 1.3s 
500 | 1.6s

**max threads 200 일때 1.3초**  
<img width="800" alt="image" src="https://github.com/user-attachments/assets/88bb5554-c183-4a61-aaca-c7791d45a4b3">  
**max threads 500 일때 1.6초**  
<img width="800" alt="image" src="https://github.com/user-attachments/assets/52e9344b-ef6f-486f-b298-768ab4fb2b39">  
**max threads 100 일때 1.5초**  
<img width="800" alt="image" src="https://github.com/user-attachments/assets/275514be-b0bc-48c1-96f5-58606681916b">  
