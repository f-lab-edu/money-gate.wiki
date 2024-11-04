# Package Structure(도메인 모델 중심 구조)
```markdown
- 도메인명/
   - application/
   - domain/
     - entity/
     - vo/
     - service/
     - exception/ 
     - dto/
      - request/
      - response/
   - controller/
   - repository/
- configuration/
- validator/
- common/

```
패키지 구조는 계층형 구조(Layered Architecture), _**도메인 모델 중심 구조(Domain-Driven Design, DDD)**_, 기능 중심 구조(Feature-based Architecture), 헥사고날 아키텍처(Hexagonal Architecture) 등이 있습니다.  
이중에서 도메인 모델 중심 구조를 채택했습니다.  
## 채택 사유  
### 1. 계층형 구조의 단점 보완
- 계층형 구조는 각 계층이 서로를 침범하기 쉽고, 도메인 로직이 여러 계층에 흩어질 가능성이 있습니다. 도메인 모델 중심 구조는 각 도메인별로 비즈니스 로직을 응집시키기 때문에, 도메인 영역이 명확히 분리되고 침범이 최소화됩니다.
### 2. 애플리케이션의 단순성 및 최소 단위 도메인 구성 가능성
- 현재 애플리케이션 특성상 복잡도가 높지 않기 때문에, 작은 단위로 패키지를 나누더라도 관리가 용이합니다. 도메인을 최소 단위로 설정하여 각 도메인별로 독립성과 응집도를 높이고, 유연한 확장성을 유지할 수 있습니다.