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

개발을 진행하면서 역할(Role) 정보를 관리하기 위해 일급 컬렉션을 사용한 roles 필드를 구성하게 되었습니다.  
일급 컬렉션을 활용하여 개별 역할을 직접 다루기보다는 Roles 클래스 내에서 역할의 상태를 관리할 수 있어 코드의 응집력을 높이고 역할 정보의 일관성을 유지할 수 있습니다.

또한, roles 필드는 JSON 형태로 데이터베이스에 저장될 수 있도록 설계되었습니다.  
이를 위해 JSON을 인식하는 컨버터를 추가하여 역할 정보가 효율적으로 변환되고 저장될 수 있게 했습니다. 이러한 구조는 역할 정보를 관리하는 코드의 가독성과 유연성을 향상시키며, 향후 _**확장에도 용이한 구성을 제공**_해줍니다.