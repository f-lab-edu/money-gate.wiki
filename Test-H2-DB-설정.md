# H2라이브러리 사용이유
H2는 MySQL, PostgreSQL, Oracle 등 다양한 RDBMS에서 사용하는 SQL 문법을 지원하며, 외부 DB 연결 없이도 테스트에 사용할 수 있는 장점이 있습니다. 또한, 메모리 기반 영속성을 지원하기 때문에 테스트 실행 시 속도가 빠르고, 테스트 환경을 빠르게 초기화할 수 있습니다.  

따라서 H2는 경량화된 테스트 데이터베이스로서, 빠른 속도와 높은 호환성을 제공하며, 실제 데이터베이스를 사용하지 않고도 다양한 DB 환경을 시뮬레이션 할 수 있는 장점이 있습니다.  

# 설정 주의 사항
```yaml
spring:
  datasource:
    url: jdbc:h2:mem:test;MODE=MYSQL;DATABASE_TO_LOWER=TRUE;CASE_INSENSITIVE_IDENTIFIERS=TRUE
```

- `MODE=MYSQL`  
이 옵션은 H2 데이터베이스가 MySQL의 SQL 문법을 따르도록 설정합니다. 프로젝트에서 MySQL을 사용하는 경우, MySQL과 동일한 SQL 문법을 적용하여 테스트할 수 있습니다.  

- `DATABASE_TO_LOWER=TRUE`  
이 설정은 데이터베이스 테이블과 컬럼 이름을 모두 소문자로 변환합니다. 현제 프로젝트에서 사용하는 DB 테이블과 컬럼명이 소문자이기 때문에, 테스트 환경에서도 일관성을 유지하기 위해 이 옵션을 설정했습니다.  

- `CASE_INSENSITIVE_IDENTIFIERS=TRUE`  
이 옵션은 데이터베이스 식별자(테이블, 컬럼, 인덱스 이름 등)에 대해 대소문자를 구분하지 않도록 설정합니다. 즉, MyTable, mytable, MYTABLE이 동일한 테이블로 인식됩니다. 이를 통해, 대소문자 구분에 의한 문제를 방지할 수 있으며, SQL 쿼리에서 식별자의 대소문자에 관계없이 동일한 동작을 보장할 수 있습니다.