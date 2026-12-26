# checkout.total_is_subtotal_minus_discount

**Current rule** (current, from [[CHK-1]]): The order total is the subtotal minus the discount.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutService.java` lines 33-33](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutService.java#L33)
- Recorded from: the baseline read at sprint 6

```java
        BigDecimal total = req.subtotal().subtract(discount);
```

## Timeline

- Sprint 1, [[CHK-1]] (current): The order total is the subtotal minus the discount.
