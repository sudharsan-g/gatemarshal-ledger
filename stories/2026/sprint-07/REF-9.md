# REF-9: Pay out instantly approved refunds at once

- Service: [[payment-service]] · Epic: REF-7
- Sprint 7 · Done · Fixed by developer, then merged
- Pull request: [#7](https://github.com/sudharsan-g/payment-service/pull/7)

## Rules

- [[payment.refund_payout]]

## Story

Owner: Priya Nair (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
Part of REF-6. This story is built in payment-service.
Rules:
- A refund approved instantly by refund-service is paid back to the card at once, with no manager approval.
- Other refunds are paid out only after a manager approves them.
