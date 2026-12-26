# CHK-7: Validate customer phone numbers at checkout

- Service: [[checkout-service]] · Epic: CHK-5
- Sprint 6 · Done · Merged
- Pull request: [#3](https://github.com/sudharsan-g/checkout-service/pull/3)

## Rules

- [[checkout.phone_valid_indian_mobile]]

## Story

Owner: Kavya Reddy (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Delivery partners can't reach customers who typed a wrong number.
Rules:
- The phone number must be a 10-digit Indian mobile number starting with 6, 7, 8 or 9.
- Checkout is rejected when the number is missing or invalid.
