# checkout.confirmed_only_when_paid

**Current rule** (current, from [[CHK-11]]): Checkout calls POST /payments on payment-service; the order is CONFIRMED only when the returned status is PAID, and any other status is shown to the customer as is.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CheckoutService.java` lines 45-48](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CheckoutService.java#L45-L48)
- Recorded from: a merged PR checked by GateMarshal

```java
            case PAID -> OrderStatus.CONFIRMED;
            case AWAITING_APPROVAL -> OrderStatus.AWAITING_APPROVAL;
            case VERIFICATION_REQUIRED -> OrderStatus.VERIFICATION_REQUIRED;
            case PAYMENT_FAILED -> OrderStatus.PAYMENT_FAILED;
```

## Timeline

- Sprint 1, [[CHK-1]] (superseded): A valid order is CONFIRMED.
- Sprint 7, [[CHK-11]] (current): Checkout calls POST /payments on payment-service; the order is CONFIRMED only when the returned status is PAID, and any other status is shown to the customer as is.
