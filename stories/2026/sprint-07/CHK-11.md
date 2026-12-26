# CHK-11: Checkout charges the order through payment-service

- Service: [[checkout-service]] · Epic: CHK-8
- Sprint 7 · Done · Merged; ledger records the contract: POST /payments returns the status, used by checkout-service
- Pull request: [#6](https://github.com/sudharsan-g/checkout-service/pull/6)

## Rules

- [[contract.post_payments_returns_status]]
- [[checkout.confirmed_only_when_paid]]

## Story

Owner: Rohan Das (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Checkout should hand payment to payment-service instead of marking orders paid itself.
Rules:
- On checkout, checkout-service calls POST /payments on payment-service.
- The order is CONFIRMED only when the returned payment status is PAID.
- Any other status (FAILED, VERIFICATION_REQUIRED, AWAITING_APPROVAL) is shown to the customer as is.
