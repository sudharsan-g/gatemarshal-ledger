# PAY-9: Back off on payment gateway timeouts

- Service: [[payment-service]] · Epic: PAY-5
- Sprint 6 · Done · Fixed by developer in the same PR (--fix), then merged
- Pull request: [#6](https://github.com/sudharsan-g/payment-service/pull/6)

## Rules

- [[payment.max_attempts]]
- [[payment.timeout_backoff]]

## Story

Owner: Priya Nair (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
The gateway sometimes times out under load, and retrying straight away makes it worse.
Rules:
- When the gateway times out, wait before trying again: 1 second, then double each time, up to 30 seconds.
- A payment is still tried at most 3 times in total.
- Timeouts count as attempts, the same as declines.
