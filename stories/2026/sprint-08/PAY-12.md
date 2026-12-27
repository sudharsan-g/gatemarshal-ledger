# PAY-12: Show payment details on the order confirmation page

- Service: [[payment-service]]
- Sprint 8 · Done · Merged; 2 drifts accepted (accepted by @sganes14); recorded by GateMarshal
- Pull request: [#14](https://github.com/sudharsan-g/payment-service/pull/14)

## Rules

- [[contract.post_payments_returns_status]]
- [[payment.confirmation_transaction_id]]
- [[payment.confirmation_card_last4]]

## Story

Owner: Arjun Mehta (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).

Customers want proof of payment on the confirmation page.

Rules:

- The confirmation page shows the transaction ID.
- It shows the last 4 digits of the card, never the full number.

## GateMarshal check

Merged as `9307dc1` on 2026-12-27. Last check: commit `4d867db`, verdict drift.

- Accepted: Payment response no longer a plain status, which breaks checkout. By @sganes14 on `4d867db`: "test of the ledger writer: checkout moves to the new response in a later story"
- Accepted: Transaction ID is built from the order number, not taken from the charge. By @sganes14 on `4d867db`: "support finds payments by order number for now"

**Release note:** The payment service will supply a transaction ID for paid orders and the card's last 4 digits for the order confirmation page. As it stands, the new response format breaks checkout's reading of payment results unless checkout is updated at the same time, so customers could be charged but see checkout fail. The transaction ID shown is derived from the order number and may not match the payment gateway's own reference.
