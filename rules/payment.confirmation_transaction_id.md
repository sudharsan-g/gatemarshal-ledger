# payment.confirmation_transaction_id

**Current rule** (current, from [[PAY-12]]): When a payment is PAID, a transaction ID made of "txn-" plus the order number is returned; for any other status no transaction ID is returned.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentResult.java` lines 7-7](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentResult.java#L7)
- Recorded from: a merged PR checked by GateMarshal

```java
        String transactionId = status == PaymentStatus.PAID ? "txn-" + order.id() : null;
```

## Timeline

- Sprint 8, [[PAY-12]] (current): When a payment is PAID, a transaction ID made of "txn-" plus the order number is returned; for any other status no transaction ID is returned.

## Accepted drift

[[PAY-12]]: Transaction ID is built from the order number, not taken from the charge. Accepted by @sganes14: "support finds payments by order number for now"
