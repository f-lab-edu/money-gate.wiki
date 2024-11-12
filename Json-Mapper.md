### JsonMapper의 추상화로 확장성 확보
JsonMapper는 JSON 데이터를 객체로 변환하거나 객체를 JSON 형식으로 변환하는 데 사용되는 유틸리티 클래스입니다.  
이 기능을 추상화 한 이유는 확장성 확보입니다. 현재는 jackson의 ObjectMapper를 사용하고 있지만 언제든 gson, FastJson으로 교체하거나 다른 라이브러리가 등장한 경우 주요로직을 변경할 필요없이 교체할 수 있습니다. 

### JsonMapper을 Bean 등록해 재사용성 증가
@Component 어노테이션을 사용하여 JsonMapperImplByObjectMapper를 Spring Bean으로 등록하고 있습니다.  
이를 통해 애플리케이션 전반에서 JsonMapper를 의존성 주입(Dependency Injection) 방식으로 사용할 수 있게 되며, 전역적으로 재사용 가능합니다.  

---

### Jackson 세부설정 관리
Bean으로 등록할 `ObjectMapper` 의 기본 설정으로 `알수없는 속성 무시`설정을 추가합니다. 기본 ObjectMapper는 이러한 설정이 없으므로 추가적으로 설정합니다.
``` java
objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
```

추가적인 설정은 해당 구현체에서 할 수 있습니다.  
등록한 JsonMapper와 속성이 다른 JsonMapper가 필요한 경우 인터페이스를 새로 정의후 추가해 사용하는 것을 권장합니다.  
