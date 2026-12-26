# CHK-9: Reserve stock when a product is added to the cart

- Service: [[checkout-service]] · Epic: CHK-8
- Sprint 6 · Done · Merged; ledger rule: stock is reserved at add-to-cart
- Pull request: [#5](https://github.com/sudharsan-g/checkout-service/pull/5)

## Rules

- [[checkout.stock_reserved_at_add_to_cart]]
- [[checkout.reserved_stock_not_sold_twice]]

## Story

Owner: Kavya Reddy (Developer, Checkout squad). Reporter: Ananya Rao (Product Owner).
Customers lose items they had in the cart because someone else bought the last one first.
Rules:
- Adding a product to the cart reserves that stock for the customer for 15 minutes.
- If the customer doesn't buy within 15 minutes, the stock is released.
- Stock that is reserved cannot be added to another customer's cart.
