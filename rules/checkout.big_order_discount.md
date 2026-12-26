# checkout.big_order_discount

**Current rule** (current, from [[CHK-3]]): An order with a subtotal above 5,000 gets 10% off; orders of 5,000 or less get no big-order discount.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutService.java` lines 54-56](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutService.java#L54-L56)
- Recorded from: the baseline read at sprint 6

```java
        if (req.subtotal().compareTo(BIG_ORDER) > 0) {
            rate = rate.add(BIG_ORDER_RATE);
        }
```

## Timeline

- Sprint 3, [[CHK-3]] (current): An order with a subtotal above 5,000 gets 10% off; orders of 5,000 or less get no big-order discount.
