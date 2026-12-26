# refund.reason_required

**Current rule** (current, from [[REF-6]]): Every refund request has a reason (DAMAGED, WRONG_ITEM, NOT_DELIVERED or OTHER), and OTHER needs a note; otherwise it is REJECTED_MISSING_REASON.

- Service: [[refund-service]]
- Code: [`src/main/java/com/shopflow/refund/RefundService.java` lines 24-29](https://github.com/sudharsan-g/refund-service/blob/35ac33907761afbb03d38d29d6d7466a32e92288/src/main/java/com/shopflow/refund/RefundService.java#L24-L29)
- Recorded from: a merged PR checked by GateMarshal

```java
        if (req.reason() == null) {
            return RefundDecision.REJECTED_MISSING_REASON;
        }
        if (req.reason() == RefundReason.OTHER && (req.note() == null || req.note().isBlank())) {
            return RefundDecision.REJECTED_MISSING_REASON;
        }
```

## Timeline

- Sprint 6, [[REF-6]] (current): Every refund request has a reason (DAMAGED, WRONG_ITEM, NOT_DELIVERED or OTHER), and OTHER needs a note; otherwise it is REJECTED_MISSING_REASON.
