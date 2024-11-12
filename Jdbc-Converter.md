# ReadingConverter, WritingConverter
특정엔티티의 프로퍼티 자료형과 DB에 저장되는 자료형이 다른 환경이 존재합니다.  
데이터를 영속화하고 조회할 때 타입이 달라지는 현상을 해결하기위해 JDBC Converter로 자료형을 변경해 줍니다.  
Users 엔티티의 프로퍼티로 1급 컬렉션인 Roles를 가집니다. 일급컬렉션이 DB에 영속화될 때 json으로 변환되어 관리하고 조회될 때 다시 1급 컬렉션으로 관리되는 것을 규칙으로 합니다.  

Jdbc Converter는 맵핑되는 타입을 상호간 변환이 가능하므로 데이터변환작업이 필요한 경우 짝을 맞추어 Converter를 만들도록 합니다.  
[참조](https://docs.spring.io/spring-data/jdbc/docs/current-SNAPSHOT/reference/html/#jdbc.entity-persistence.custom-converters)

```java
@Slf4j
@ReadingConverter
@Component
public class JsonToRolesReadingConverter implements Converter<String, Roles> {
    private JsonMapper jsonMapper;

    @Autowired
    public void setJsonMapper(JsonMapper jsonMapper) {
        this.jsonMapper = jsonMapper;
    }

    @Override
    public Roles convert(String source) {
        try {
            RolesDto roles = jsonMapper.readValue(source, RolesDto.class);
            return roles.toEntity();
        } catch (JsonProcessingException e) {
            log.error("Failed to convert json to Roles", e);
            throw new RuntimeException(e);
        }
    }
}

@Slf4j
@WritingConverter
@Component
public class RolesToJsonWritingConverter implements Converter<Roles, String> {

    private JsonMapper jsonMapper;

    @Autowired
    public void setJsonMapper(JsonMapper jsonMapper) {
        this.jsonMapper = jsonMapper;
    }

    @Override
    public String convert(Roles source) {
        try {
            return jsonMapper.writeValueAsString(source.toDto());
        } catch (JsonProcessingException e) {
            log.error("Failed to convert Roles to json", e);
            throw new RuntimeException(e);
        }
    }
}


```
