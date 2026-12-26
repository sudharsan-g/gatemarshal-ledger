# checkout.reserved_stock_not_sold_twice

**Current rule** (current, from [[CHK-9]]): Stock reserved in one customer's cart cannot go into another customer's cart; a reservation not bought within 15 minutes is released.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/StockService.java` lines 37-44](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/StockService.java#L37-L44)
- Recorded from: a merged PR checked by GateMarshal

```java
    public synchronized int available(String sku) {
        Instant now = clock.instant();
        int held = reservations.stream()
                .filter(r -> r.sku().equals(sku) && r.isActive(now))
                .mapToInt(Reservation::quantity)
                .sum();
        return onHand(sku) - held;
    }
```

## Timeline

- Sprint 6, [[CHK-9]] (current): Stock reserved in one customer's cart cannot go into another customer's cart; a reservation not bought within 15 minutes is released.
