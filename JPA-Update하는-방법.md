```java
@Entity
@org.hibernate.annotations.DynamicUpdate
public class Order_details{

}
```
`@org.hibernate.annotations.DynamicUpdate` 붙이고 
```java
@Autowired
Order_detailsRepository orderRepository;

order_details.setReview(1);
order_detailsRepository.save(order_details);
```
자동으로 update데이터만 저장된다