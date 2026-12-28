# payment.transaction_id

**Current rule** (current, from [[PAY-12]]): A paid order's transaction ID is "txn-" plus the order number.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentResult.java` lines 7-7](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentResult.java#L7)
- Recorded from: a merged PR checked by GateMarshal
- Confirmed by @sganes14 on 2026-12-28, reworded from: When a payment is PAID, a transaction ID made from "txn-" plus the order number is returned; for any other status no transaction ID is returned.

```java
        String transactionId = status == PaymentStatus.PAID ? "txn-" + order.id() : null;
```

## Timeline

- Sprint 8, [[PAY-12]] (current): A paid order's transaction ID is "txn-" plus the order number.

## Accepted drift

[[PAY-12]]: Transaction ID is made up from the order number. Accepted by @sganes14: "support finds payments by order number for now"
