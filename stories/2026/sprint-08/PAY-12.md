# PAY-12: Show payment details on the order confirmation page

- Service: [[payment-service]]
- Sprint 8 · Done · Merged; 2 drifts open at merge; recorded by GateMarshal
- Pull request: [#15](https://github.com/sudharsan-g/payment-service/pull/15)

## Rules

- [[contract.post_payments_returns_status]]
- [[payment.confirmation_transaction_id]] (awaiting confirmation)
- [[payment.confirmation_card_last4]] (awaiting confirmation)

## Story

Owner: Arjun Mehta (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).

Customers want proof of payment on the confirmation page.

Rules:

- The confirmation page shows the transaction ID.
- It shows the last 4 digits of the card, never the full number.

## GateMarshal check

Merged as `67f4b22` on 2026-12-28. Last check: commit `4d867db`, verdict drift.

- Open at merge: Payment response no longer matches what checkout expects
- Open at merge: Transaction ID is just the order number with a prefix

**Release note:** Payment details for the confirmation page become available: a transaction ID for paid orders and the last 4 digits of the card. As it stands, the new response format breaks checkout's reading of the payment result unless checkout is updated at the same time. The transaction ID is derived from the order number rather than taken from the actual charge, so it may not work as proof of payment.
