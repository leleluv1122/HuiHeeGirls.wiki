```java
@Entity
@org.hibernate.annotations.DynamicUpdate
public class Order{

}
```
`@org.hibernate.annotations.DynamicUpdate` 붙이면 자동으로 update데이터만 저장된다