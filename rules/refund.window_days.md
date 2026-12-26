# refund.window_days

**Current rule** (current, from [[REF-5]]): A refund can be requested up to 30 days after the order date (day 30 included); later requests are REJECTED_WINDOW_EXPIRED.

- Service: [[refund-service]]
- Code: [`src/main/java/com/shopflow/refund/RefundService.java` lines 30-33](https://github.com/sudharsan-g/refund-service/blob/35ac33907761afbb03d38d29d6d7466a32e92288/src/main/java/com/shopflow/refund/RefundService.java#L30-L33)
- Recorded from: a merged PR checked by GateMarshal

```java
        long age = ChronoUnit.DAYS.between(req.orderDate(), LocalDate.now(clock));
        if (age > REFUND_WINDOW_DAYS) {
            return RefundDecision.REJECTED_WINDOW_EXPIRED;
        }
```

## Timeline

- Sprint 3, [[REF-2]] (superseded): A refund can be requested up to 15 days after the order date.
- Sprint 5, [[REF-3]] (superseded): A refund can be requested up to 15 days after the order date, day 15 included.
- Sprint 6, [[REF-5]] (current): A refund can be requested up to 30 days after the order date (day 30 included); later requests are REJECTED_WINDOW_EXPIRED.
