# payment.refund_payout

**Current rule** (current, from [[REF-9]]): A refund that refund-service approved instantly (under 2,000) is paid back to the customer's card at once; every other refund is paid out only after a manager approves it.

- Service: [[payment-service]], binds [[refund-service]]
- Code: [`src/main/java/com/shopflow/payment/RefundPayoutService.java` lines 20-27](https://github.com/sudharsan-g/payment-service/blob/758c57390428fbad4fc10501599cd8f9683ef082/src/main/java/com/shopflow/payment/RefundPayoutService.java#L20-L27)
- Recorded from: a merged PR checked by GateMarshal

```java
    public PayoutStatus release(RefundPayout payout) {
        // Instantly approved refunds under 2,000 are paid out at once; everything else waits for a manager.
        boolean instant = payout.instantlyApproved() && payout.amount().compareTo(INSTANT_LIMIT) < 0;
        if (!instant && !payout.managerApproved()) {
            return PayoutStatus.HELD_FOR_APPROVAL;
        }
        return gateway.charge(payout.orderId(), payout.amount().negate()) ? PayoutStatus.RELEASED : PayoutStatus.FAILED;
    }
```

## Timeline

- Sprint 7, [[REF-9]] (current): A refund that refund-service approved instantly (under 2,000) is paid back to the customer's card at once; every other refund is paid out only after a manager approves it.
