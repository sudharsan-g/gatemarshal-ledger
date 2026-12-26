# PAY-3: Charge only verified cards

- Service: [[payment-service]]
- Sprint 2 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[payment.verified_card_only]]

## Story

Owner: Priya Nair (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
Chargebacks went up after we started taking unverified cards.
Rules:
- A card that is not verified is never charged.
- Until the card is verified, the payment status is VERIFICATION_REQUIRED.
