# checkout.awaiting_approval_over_50000

**Current rule** (current, from [[CHK-6]]): An order whose total is over 50,000 gets the status AWAITING_APPROVAL instead of being charged and confirmed.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutService.java` lines 35-37](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutService.java#L35-L37)
- Recorded from: a merged PR checked by GateMarshal

```java
        if (total.compareTo(APPROVAL_THRESHOLD) > 0) {
            return new CheckoutResult(OrderStatus.AWAITING_APPROVAL, discount, total, orderId);
        }
```

## Timeline

- Sprint 6, [[CHK-6]] (current): An order whose total is over 50,000 gets the status AWAITING_APPROVAL instead of being charged and confirmed.
