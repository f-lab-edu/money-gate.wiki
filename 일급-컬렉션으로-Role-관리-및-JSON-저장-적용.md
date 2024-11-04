```java
@Table("users")
public class User {
    @Id
    private Long id;
    private String email;
    private String nickName;
    private String profileImage;
    private Roles roles;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
    
   //중략
}

@Slf4j
public class Roles {
    private List<Role> roles;

    public Roles(List<Role> roles) {
        this.roles = roles;
    }

    public boolean contains(Role role) {
        return roles.contains(role);
    }

    public RolesDto toDto() {
        return new RolesDto(roles);
    }
}
```
### 일급 컬렉션
일급 컬렉션은 컬렉션관련 비지니스 로직을 한곳에서 관리해 응집도를 높이는 객체입니다.

### 사용이유
**1. 일급컬렉션을 이용한 비지니스 로직을 높은 응집도로 유지 및 확장성 확보**  
- Role 추가, 삭제 등의 비즈니스 로직을 한곳에서 관리하여 응집도를 높이고, 확장이 필요할 때 쉽게 수정할 수 있습니다.

**2. 코드의 가독성 향상 ** 
- Role 추가, 삭제 시 부가 조건을 일급 컬렉션 내에서 처리하여 호출부에서는 간결하게 표현할 수 있어 가독성이 좋아집니다.

**3. 컨버터를 추가하여 역할 정보가 효율적으로 변환되고 저장**
- JSON 컨버터를 통해 Role 정보가 효율적으로 변환되고 저장될 수 있게 해, 데이터베이스와의 호환성을 높입니다.