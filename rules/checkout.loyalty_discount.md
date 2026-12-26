# checkout.loyalty_discount

**Current rule** (current, from [[CHK-10]]): Loyalty members get an extra 5% off the subtotal on top of the big-order discount; no order gets more than 2,000 discount in total.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutService.java` lines 60-61](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutService.java#L60-L61)
- Recorded from: a merged PR checked by GateMarshal

```java
        BigDecimal discount = req.subtotal().multiply(rate.add(LOYALTY_RATE)).setScale(2, RoundingMode.HALF_UP);
        return discount.min(MAX_DISCOUNT);
```

## Timeline

- Sprint 7, [[CHK-10]] (current): Loyalty members get an extra 5% off the subtotal on top of the big-order discount; no order gets more than 2,000 discount in total.
