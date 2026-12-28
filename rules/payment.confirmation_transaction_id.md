# payment.confirmation_transaction_id

**Awaiting confirmation** (from [[PAY-12]]): When the payment is PAID, a transaction ID made of "txn-" plus the order number is returned; for any other status no transaction ID is returned.

New to the ledger: drift checks use it once a tech lead confirms it.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentResult.java` lines 7-7](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentResult.java#L7)
- Recorded from: a merged PR checked by GateMarshal

```java
        String transactionId = status == PaymentStatus.PAID ? "txn-" + order.id() : null;
```

## Timeline

- Sprint 8, [[PAY-12]] (awaiting_confirmation): When the payment is PAID, a transaction ID made of "txn-" plus the order number is returned; for any other status no transaction ID is returned.
