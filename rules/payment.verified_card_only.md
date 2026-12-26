# payment.verified_card_only

**Current rule** (current, from [[PAY-10]]): A card that is not verified is never charged; until it is, the payment is VERIFICATION_REQUIRED. A returning customer (3 or more paid orders) paying with a saved card verified on an earlier order counts as verified.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentService.java` lines 34-36](https://github.com/sudharsan-g/payment-service/blob/758c57390428fbad4fc10501599cd8f9683ef082/src/main/java/com/shopflow/payment/PaymentService.java#L34-L36)
- Recorded from: a merged PR checked by GateMarshal

```java
        if (!order.verifiedCard()) {
            return PaymentStatus.VERIFICATION_REQUIRED;
        }
```

## Timeline

- Sprint 2, [[PAY-3]] (superseded): A card that is not verified is never charged; until it is, the payment is VERIFICATION_REQUIRED.
- Sprint 7, [[PAY-10]] (current): A card that is not verified is never charged; until it is, the payment is VERIFICATION_REQUIRED. A returning customer (3 or more paid orders) paying with a saved card verified on an earlier order counts as verified.
