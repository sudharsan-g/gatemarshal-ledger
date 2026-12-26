# CHK-3: 10% off big orders

- Service: [[checkout-service]]
- Sprint 3 · Done · Merged
- Merged before GateMarshal was installed; its rules were read from the code at the baseline.

## Rules

- [[checkout.big_order_discount]]

## Story

Owner: Rohan Das (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Marketing wants to push larger baskets.
Rules:
- An order with a subtotal above 5,000 gets 10% off.
- Orders of 5,000 or less get no discount.
