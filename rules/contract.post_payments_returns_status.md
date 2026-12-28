# contract.post_payments_returns_status

**Current rule** (current, from [[PAY-12]]): POST /payments takes the order and returns a group of details (payment status, transaction ID and card's last 4 digits) instead of only the payment status as a plain value.

- Service: [[payment-service]], binds [[checkout-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentController.java` lines 20-21](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentController.java#L20-L21)
- Recorded from: a merged PR checked by GateMarshal

```java
    public PaymentResult pay(@RequestBody Order order) {
        return PaymentResult.of(order, payments.pay(order));
```

## Timeline

- Sprint 7, [[CHK-11]] (superseded): Contract between checkout-service and payment-service: POST /payments takes the order and returns only the payment status as a plain value (PAID, PAYMENT_FAILED, VERIFICATION_REQUIRED or AWAITING_APPROVAL). checkout-service reads the response body as that status; changing the response shape breaks checkout.
- Sprint 8, [[PAY-12]] (current): POST /payments takes the order and returns a group of details (payment status, transaction ID and card's last 4 digits) instead of only the payment status as a plain value.

## Accepted drift

[[PAY-12]]: Payment reply no longer a plain status, which breaks checkout. Accepted by @sganes14: "checkout moves to the new response in CHK-16 /gatemarshal accept 2 support finds payments by order number for now"
