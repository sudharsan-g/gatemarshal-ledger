# CHK-1: Price the cart and confirm the order

- Service: [[checkout-service]]
- Sprint 1 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[checkout.total_is_subtotal_minus_discount]]
- [[checkout.confirmed_only_when_paid]]

## Story

Owner: Rohan Das (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Customers need to place an order and see what they pay.
Rules:
- The total is the subtotal minus any discount.
- A valid order is CONFIRMED.
