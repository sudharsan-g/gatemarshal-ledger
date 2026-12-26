# payment.charge_confirmed_order

**Current rule** (current, from [[PAY-1]]): A confirmed order is charged through the payment gateway; the payment is PAID when the charge goes through.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentService.java` lines 41-43](https://github.com/sudharsan-g/payment-service/blob/758c57390428fbad4fc10501599cd8f9683ef082/src/main/java/com/shopflow/payment/PaymentService.java#L41-L43)
- Recorded from: the baseline read at sprint 6

```java
                if (gateway.charge(order.id(), order.amount())) {
                    return PaymentStatus.PAID;
                }
```

## Timeline

- Sprint 1, [[PAY-1]] (current): A confirmed order is charged through the payment gateway; the payment is PAID when the charge goes through.
