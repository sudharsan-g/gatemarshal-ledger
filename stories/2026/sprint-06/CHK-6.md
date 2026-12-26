# CHK-6: Show 'awaiting approval' for orders over 50,000

- Service: [[checkout-service]] · Epic: PAY-6
- Sprint 6 · Done · Merged
- Pull request: [#2](https://github.com/sudharsan-g/checkout-service/pull/2)

## Rules

- [[checkout.awaiting_approval_over_50000]]

## Story

Owner: Rohan Das (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Goes with PAY-6: customers should know why a large order is not confirmed yet.
Rules:
- An order whose total is over 50,000 gets the status AWAITING_APPROVAL instead of CONFIRMED.
- Orders of 50,000 or less are CONFIRMED as before.
