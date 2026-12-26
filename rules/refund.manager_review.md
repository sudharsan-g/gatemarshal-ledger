# refund.manager_review

**Current rule** (current, from [[REF-8]]): A refund of 2,000 or more waits for a manager's review (PENDING_REVIEW).

- Service: [[refund-service]]
- Code: [`src/main/java/com/shopflow/refund/RefundService.java` lines 37-37](https://github.com/sudharsan-g/refund-service/blob/35ac33907761afbb03d38d29d6d7466a32e92288/src/main/java/com/shopflow/refund/RefundService.java#L37)
- Recorded from: a merged PR checked by GateMarshal

```java
        return RefundDecision.PENDING_REVIEW;
```

## Timeline

- Sprint 1, [[REF-1]] (superseded): Every refund request waits for a manager's review (PENDING_REVIEW).
- Sprint 7, [[REF-8]] (current): A refund of 2,000 or more waits for a manager's review (PENDING_REVIEW).
