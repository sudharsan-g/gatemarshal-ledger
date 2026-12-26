# checkout.phone_valid_indian_mobile

**Current rule** (current, from [[CHK-7]]): Checkout is rejected with REJECTED_INVALID_PHONE unless the phone number is a 10-digit Indian mobile number starting with 6, 7, 8 or 9.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/PhoneValidator.java` lines 8-8](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/PhoneValidator.java#L8)
- Recorded from: a merged PR checked by GateMarshal

```java
    private static final Pattern MOBILE = Pattern.compile("^[6-9]\\d{9}$");
```

## Timeline

- Sprint 2, [[CHK-2]] (superseded): An order without a phone number is rejected with REJECTED_INVALID_PHONE.
- Sprint 6, [[CHK-7]] (current): Checkout is rejected with REJECTED_INVALID_PHONE unless the phone number is a 10-digit Indian mobile number starting with 6, 7, 8 or 9.
