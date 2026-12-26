# PAY-4: Retry failed charges

- Service: [[payment-service]]
- Sprint 4 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[payment.max_attempts]]

## Story

Owner: Arjun Mehta (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
The gateway declines some charges that go through a moment later.
Rules:
- A failed charge is tried again, up to 5 attempts in total.
- If all 5 attempts fail, the payment is FAILED.
