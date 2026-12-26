# PAY-1: Take card payments for confirmed orders

- Service: [[payment-service]]
- Sprint 1 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[payment.charge_confirmed_order]]

## Story

Owner: Priya Nair (Developer, Payments squad). Reporter: Ananya Rao (Product Owner).
As a shop, we need to charge the customer's card when an order is confirmed.
Rules:
- A confirmed order is charged through the payment gateway.
- The payment status is PAID when the charge goes through, FAILED when it doesn't.
