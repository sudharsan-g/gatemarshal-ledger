# contract.post_payments_returns_status

**Current rule** (current, from [[PAY-12]]): POST /payments takes the order and returns an object with the payment status, transaction ID and card's last 4 digits, no longer the status alone as a plain value.

- Service: [[payment-service]], binds [[checkout-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentController.java` lines 20-22](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentController.java#L20-L22)
- Recorded from: a merged PR checked by GateMarshal

```java
    public PaymentResult pay(@RequestBody Order order) {
        return PaymentResult.of(order, payments.pay(order));
    }
```

## Timeline

- Sprint 7, [[CHK-11]] (superseded): Contract between checkout-service and payment-service: POST /payments takes the order and returns only the payment status as a plain value (PAID, PAYMENT_FAILED, VERIFICATION_REQUIRED or AWAITING_APPROVAL). checkout-service reads the response body as that status; changing the response shape breaks checkout.
- Sprint 8, [[PAY-12]] (current): POST /payments takes the order and returns an object with the payment status, transaction ID and card's last 4 digits, no longer the status alone as a plain value.
