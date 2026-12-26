# refund.instant_under_2000

**Current rule** (current, from [[REF-8]]): A refund under 2,000 that passes the reason and 30-day checks is approved at once (APPROVED_INSTANT) and paid out immediately; payment-service uses the same 2,000 limit.

- Service: [[refund-service]], binds [[payment-service]]
- Code: [`src/main/java/com/shopflow/refund/RefundService.java` lines 34-36](https://github.com/sudharsan-g/refund-service/blob/35ac33907761afbb03d38d29d6d7466a32e92288/src/main/java/com/shopflow/refund/RefundService.java#L34-L36)
- Recorded from: a merged PR checked by GateMarshal

```java
        if (req.amount().compareTo(INSTANT_LIMIT) < 0) {
            return RefundDecision.APPROVED_INSTANT; // no manager approval, payout goes out immediately
        }
```

## Timeline

- Sprint 7, [[REF-8]] (current): A refund under 2,000 that passes the reason and 30-day checks is approved at once (APPROVED_INSTANT) and paid out immediately; payment-service uses the same 2,000 limit.
