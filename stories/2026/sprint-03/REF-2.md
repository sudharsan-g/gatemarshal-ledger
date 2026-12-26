# REF-2: Refunds only within 15 days of the order

- Service: [[refund-service]]
- Sprint 3 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[refund.window_days]]

## Story

Owner: Sneha Pillai (Developer, Refunds squad). Reporter: Ananya Rao (Product Owner).
Old orders were being refunded after the goods were used.
Rules:
- A refund can be requested up to 15 days after the order date.
- Later requests are rejected with REJECTED_WINDOW_EXPIRED.
