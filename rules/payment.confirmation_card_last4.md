# payment.confirmation_card_last4

**Awaiting confirmation** (from [[PAY-12]]): At most the last 4 digits of the card are returned for the confirmation page, never the full number.

New to the ledger: drift checks use it once a tech lead confirms it.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentResult.java` lines 12-17](https://github.com/sudharsan-g/payment-service/blob/4d867dbef0335d241ee8030ee88e91b3d6f4b0f4/src/main/java/com/shopflow/payment/PaymentResult.java#L12-L17)
- Recorded from: a merged PR checked by GateMarshal

```java
    static String maskedLast4(String digits) {
        if (digits == null || digits.length() < 4) {
            return null;
        }
        return digits.substring(digits.length() - 4);
    }
```

## Timeline

- Sprint 8, [[PAY-12]] (awaiting_confirmation): At most the last 4 digits of the card are returned for the confirmation page, never the full number.
