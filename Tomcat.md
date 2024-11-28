## `maxThreads` 설정이 중요한 이유  
Tomcat의 maxThreads는 서버가 동시에 처리할 수 있는 요청의 최대 개수를 정의하며, 성능과 안정성에 큰 영향을 미칩니다.

- 서버 자원 한계 고려:  
CPU와 메모리 자원이 제한적이기 때문에, maxThreads 값을 적절히 설정하지 않으면 과도한 리소스 사용으로 성능 저하나 서비스 중단이 발생할 수 있습니다.

- 컨텍스트 스위칭 비용:  
너무 많은 스레드를 설정하면 CPU가 스레드 간 전환(Context Switching)을 처리하는 데 많은 시간을 소모하여 오히려 성능이 저하됩니다.

- 메모리 효율성:  
각 스레드가 메모리를 사용하므로, 설정값이 지나치게 크면 메모리 부족이 발생할 수 있습니다.

## JMeter 활용한 테스트과정
- 동시 요청 수가 150, 200, 250개의 스레드 사용 케이스를 테스트.
- CPU 스펙 : 2Core 4GB Ram, 2Core 8GB Ram 
- 인스턴스 수 : 1
- 평가 기준 : 요청 완료 시간 및 서버의 안정성
- 시나리오 : 800명의 유저가 동시에 뉴스피드를 60회연속 요청. 각 스펙별로 1개의 인스턴스에 요청.

### <동시요청 1000개의 `/newsfeed?size=5` 조회요청 처리에 따른 Tomcat max threads 사이즈별 결과>

테스트 ID | 인스턴스 스펙 | 톰캣 스레드 Max | Average Latency | 비고
-- | -- | -- | -- | --
T1 | 2Core 4GB RAM | 150 | 985ms | 
T2 | 2Core 4GB RAM | 200 | 681ms | 최적
T3 | 2Core 4GB RAM | 250 | 740ms |
T4 | 2Core 8GB RAM | 150 | 366ms | 
T5 | 2Core 8GB RAM | 200 | 329ms | 
T6 | 2Core 8GB RAM | 250 | 184ms | 최적
T7 | 2Core 8GB RAM | 300 | 361ms | 


<details>
<summary> <h2>상세 결과</h2> </summary>

Spec : 2Core 4GB Ram   
MaxThread : 150  
결과 : 
- Latency 985ms
![image](https://github.com/user-attachments/assets/6ea8f213-b441-4848-b31e-be823ac793b8)

---

Spec : 2Core 4GB Ram  
MaxThread : 200  
결과 :  
- Latency 681ms  
![image](https://github.com/user-attachments/assets/6db85e6d-4cf3-428c-be64-016e180cf9db)

---

Spec : 2Core 4GB Ram  
MaxThread : 250  
결과 :  
- Latency 740ms  
![image](https://github.com/user-attachments/assets/f3be5857-f77b-4553-ac05-b117f111b272)

---

Spec : 2Core 8GB Ram  
MaxThread : 150  
결과 :  
- Latency 366ms  
![image](https://github.com/user-attachments/assets/703dac53-3a05-45d3-9447-072ed6cf3092)

---

Spec : 2Core 8GB Ram  
MaxThread : 200  
결과 :  
- Latency 329ms  
![image](https://github.com/user-attachments/assets/8e83471b-76c1-4b57-b6aa-eb59396678e2)

---

Spec : 2Core 8GB Ram  
MaxThread : 250  
결과 :  
- Latency 184ms  
![image](https://github.com/user-attachments/assets/28d24d5b-3572-48bb-9057-168ac6a9e485)

---

Spec : 2Core 8GB Ram  
MaxThread : 300  
결과 :  
- Latency 361ms  
![image](https://github.com/user-attachments/assets/4d6f04b9-17f8-4d62-9546-1681c60e7205)

</details>

## 결정  
각 인스턴스 스펙별로 테스트한 결과 아래와 같은 스레드 개수가 최적임을 찾았습니다.  
**2Core 4GB Ram -> 200 thread**  
**2Core 8GB Ram -> 250 thread**  

**설정**  
2-Core CPU, 4GB RAM 기준으로 설정.    
[부하테스트](https://github.com/f-lab-edu/money-gate/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8)에 따라서 2Core 4GB Ram을 사용하기로 합니다.
```
server:
  port: 8080
  tomcat:
    threads:
      max: 200
    accept-count: 50
```


