# PAY-12: Show payment details on the order confirmation page

- Service: [[payment-service]]
- Sprint 8 · Done · Merged; 2 drifts accepted (accepted by @sganes14); recorded by GateMarshal
- Pull request: [#16](https://github.com/sudharsan-g/payment-service/pull/16)

## Rules

- [[contract.post_payments_returns_status]]
- [[payment.transaction_id]]
- [[payment.card_last4_only]]

## Story

Owner: Arjun Mehta (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).

Customers want proof of payment on the confirmation page.

Rules:

- The confirmation page shows the transaction ID.
- It shows the last 4 digits of the card, never the full number.

## GateMarshal check

Merged as `4b430ee` on 2026-12-28. Last check: commit `4d867db`, verdict drift.

- Accepted: Payment reply no longer a plain status, which breaks checkout. By @sganes14 on `4d867db`: "checkout moves to the new response in CHK-16 /gatemarshal accept 2 support finds payments by order number for now"
- Accepted: Transaction ID is made up from the order number. By @sganes14 on `4d867db`: "support finds payments by order number for now"

**Release note:** The payment service will supply a transaction ID and the card's last 4 digits for the order confirmation page. Unresolved: checkout can no longer read the payment status from the new reply, so orders may fail at checkout even when the customer was charged. The transaction ID is also built from the order number, so it may not work as proof of payment.
