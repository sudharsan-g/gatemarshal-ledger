# checkout-service

Prices the cart, validates the customer, reserves stock in the cart and hands payment to payment-service.

- Squad: Checkout · Tech lead: Meera Iyer
- Baseline: GateMarshal was installed at the start of sprint 6. Rules from sprints 1-5 were read from the code on that day (T39 baseline) and confirmed by each squad's tech lead.
- Ledger built from main at `cca7cb0`

## Current rules

- [[contract.post_payments_returns_status]]: Contract between checkout-service and payment-service: POST /payments takes the order and returns only the payment status as a plain value (PAID, PAYMENT_FAILED, VERIFICATION_REQUIRED or AWAITING_APPROVAL). checkout-service reads the response body as that status; changing the response shape breaks checkout.
- [[checkout.total_is_subtotal_minus_discount]]: The order total is the subtotal minus the discount.
- [[checkout.big_order_discount]]: An order with a subtotal above 5,000 gets 10% off; orders of 5,000 or less get no big-order discount.
- [[checkout.loyalty_discount]]: Loyalty members get an extra 5% off the subtotal on top of the big-order discount; no order gets more than 2,000 discount in total.
- [[checkout.phone_valid_indian_mobile]]: Checkout is rejected with REJECTED_INVALID_PHONE unless the phone number is a 10-digit Indian mobile number starting with 6, 7, 8 or 9.
- [[checkout.awaiting_approval_over_50000]]: An order whose total is over 50,000 gets the status AWAITING_APPROVAL instead of being charged and confirmed.
- [[checkout.confirmed_only_when_paid]]: Checkout calls POST /payments on payment-service; the order is CONFIRMED only when the returned status is PAID, and any other status is shown to the customer as is.
- [[checkout.confirmation_shows_discount_and_total]]: The order confirmation shows the discount and the final total to pay.
- [[checkout.stock_reserved_at_add_to_cart]]: Adding a product to the cart reserves that stock for the customer for 15 minutes; if the stock is not free the item is not added (OUT_OF_STOCK). Stock is reserved at add to cart, not at payment.
- [[checkout.reserved_stock_not_sold_twice]]: Stock reserved in one customer's cart cannot go into another customer's cart; a reservation not bought within 15 minutes is released.

## Story history

- Sprint 1: [[CHK-1]] Price the cart and confirm the order
- Sprint 2: [[CHK-2]] Phone number is required at checkout
- Sprint 3: [[CHK-3]] 10% off big orders
- Sprint 5: [[CHK-4]] Show the discount and the total on the confirmation
- Sprint 6: [[CHK-6]] Show 'awaiting approval' for orders over 50,000
- Sprint 6: [[CHK-7]] Validate customer phone numbers at checkout
- Sprint 6: [[CHK-9]] Reserve stock when a product is added to the cart
- Sprint 7: [[CHK-10]] Loyalty members get an extra 5% off
- Sprint 7: [[CHK-11]] Checkout charges the order through payment-service
