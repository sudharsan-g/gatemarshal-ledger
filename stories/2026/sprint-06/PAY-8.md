# PAY-8: Orders over 50,000 wait for manager approval

- Service: [[payment-service]] · Epic: PAY-6
- Sprint 6 · Done · Merged
- Pull request: [#5](https://github.com/sudharsan-g/payment-service/pull/5)

## Rules

- [[payment.manager_approval_over_50000]]

## Story

Owner: Arjun Mehta (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
Finance asked for a second pair of eyes on large orders after a fraud case.
Rules:
- An order over 50,000 is not charged until a manager approves it.
- Until then the payment status is AWAITING_APPROVAL.
- Orders of 50,000 or less are charged as before.
