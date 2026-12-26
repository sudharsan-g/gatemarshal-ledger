# CHK-2: Phone number is required at checkout

- Service: [[checkout-service]]
- Sprint 2 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[checkout.phone_valid_indian_mobile]]

## Story

Owner: Kavya Reddy (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Delivery partners call customers before delivery.
Rules:
- An order without a phone number is rejected with REJECTED_INVALID_PHONE.
