# 배경
인프라 모니터링에 있어서 애플리케이션 뿐만아니라 미들웨어 인프라도 함께 모니터링 해주어야 합니다. SpringBoot 에서 Prometheus 옵션을 설정하고 Grafana서버에서 메트릭을 수집하고 있지만 DB에 해당하는 메트릭도 수집을 해야 합니다. 그러므로 MySQL DB로 메트릭을 수집할 exporter를 모니터링 서버에 설치합니다. 그리고 그라파나로 연동을 해주어야 합니다.  
[mysqld-exporter](https://github.com/prometheus/mysqld_exporter)를 설정하고 실행시 DB_HOST, DB_PASSWORD등 환경값을 입력해주어야 하는데 **`실행 명령어로 넣는 Flag 형식 사용시 값이 누락되는 오류가 있습니다`**. 그러므로 권장사항인 .my.cnf 파일로 환경값을 입력하고 이것을 실행하는 방법을 사용해야 합니다.  
[mysqld-exporter사용버전 0.16.0](https://github.com/prometheus/mysqld_exporter/releases/tag/v0.16.0)

# 해결
1. `.my.cnf` 파일 작성 후 Docker Container 생성시 run option으로 전달
**.my.cnf**
```bash
    [client]
    user = [DB_USER_ID]
    password = [DB_PASSWORD]
    host = [DB_HOST_ADDRESS]
    port = [DB_PORT]
```
2. 프로메테우스 `prometheus.yml`에 mydqld-exporter 인식시키기
```
  - job_name: "mysql"  
    scrape_timeout: 4s 
    static_configs:
      - targets: ["127.0.0.1:9104"]
```
3. mysql 메트릭을 grafana 보드에 노출시킵니다  
[14057 아이디값의 대시보드를 사용합니다.](https://grafana.com/grafana/dashboards/14057-mysql/)
