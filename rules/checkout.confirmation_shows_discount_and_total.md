# checkout.confirmation_shows_discount_and_total

**Current rule** (current, from [[CHK-4]]): The order confirmation shows the discount and the final total to pay.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutResult.java` lines 5-5](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutResult.java#L5)
- Recorded from: the baseline read at sprint 6

```java
public record CheckoutResult(OrderStatus status, BigDecimal discount, BigDecimal total, String orderId) {
```

## Timeline

- Sprint 5, [[CHK-4]] (current): The order confirmation shows the discount and the final total to pay.
