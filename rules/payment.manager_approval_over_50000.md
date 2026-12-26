# payment.manager_approval_over_50000

**Current rule** (current, from [[PAY-8]]): An order over 50,000 is not charged until a manager approves it; until then the payment is AWAITING_APPROVAL. Orders of 50,000 or less are charged as before.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/ApprovalService.java` lines 11-15](https://github.com/sudharsan-g/payment-service/blob/758c57390428fbad4fc10501599cd8f9683ef082/src/main/java/com/shopflow/payment/ApprovalService.java#L11-L15)
- Recorded from: a merged PR checked by GateMarshal

```java
    static final BigDecimal APPROVAL_THRESHOLD = new BigDecimal("50000");

    public boolean requiresApproval(Order order) {
        return order.amount().compareTo(APPROVAL_THRESHOLD) > 0 && !order.managerApproved();
    }
```

## Timeline

- Sprint 6, [[PAY-8]] (current): An order over 50,000 is not charged until a manager approves it; until then the payment is AWAITING_APPROVAL. Orders of 50,000 or less are charged as before.
