# PAY-7: Limit payment retries to 3

- Service: [[payment-service]] · Epic: PAY-5
- Sprint 6 · Done · Merged
- Pull request: [#4](https://github.com/sudharsan-g/payment-service/pull/4)

## Rules

- [[payment.max_attempts]]
- [[payment.failure_notice]]

## Story

Owner: Priya Nair (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
As a customer, I don't want my card charged again and again when a payment keeps failing.
Rules:
- A failed payment is tried at most 3 times in total.
- After the last failed attempt, the customer is told the payment failed.
Today the service tries up to 5 times and says nothing to the customer.
