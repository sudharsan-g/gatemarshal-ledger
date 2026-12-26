# REF-5: Allow refunds within 30 days of the order

- Service: [[refund-service]] · Epic: REF-4
- Sprint 6 · Done · Merged
- Pull request: [#2](https://github.com/sudharsan-g/refund-service/pull/2)

## Rules

- [[refund.window_days]]

## Story

Owner: Sneha Pillai (Developer, Refunds squad). Reporter: Ananya Rao (Product Owner).
Customers complain that 15 days is too short for gifts.
Rules:
- A refund can be requested up to 30 days after the order date.
- Requests after 30 days are rejected with REJECTED_WINDOW_EXPIRED.
