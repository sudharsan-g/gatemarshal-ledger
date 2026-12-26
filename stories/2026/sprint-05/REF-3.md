# REF-3: Refunds requested on day 15 were rejected

- Service: [[refund-service]]
- Sprint 5 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[refund.window_days]]

## Story

Owner: Sneha Pillai (Developer, Refunds squad). Reporter: Ananya Rao (Product Owner).
A customer asking on the 15th day was told the window had expired.
Expected:
- A request on day 15 after the order is still allowed.
- A request on day 16 is rejected.
