# checkout.stock_reserved_at_add_to_cart

**Current rule** (current, from [[CHK-9]]): Adding a product to the cart reserves that stock for the customer for 15 minutes; if the stock is not free the item is not added (OUT_OF_STOCK). Stock is reserved at add to cart, not at payment.

- Service: [[checkout-service]]
- Code: [`src/main/java/com/shopflow/checkout/CartService.java` lines 27-32](https://github.com/sudharsan-g/checkout-service/blob/cca7cb0831c24bcae6a77a0459bbc0ec90683bcb/src/main/java/com/shopflow/checkout/CartService.java#L27-L32)
- Recorded from: a merged PR checked by GateMarshal

```java
    public CartResult addItem(String customerId, AddToCartRequest item) {
        Instant until = clock.instant().plus(RESERVATION_TIME);
        if (!stock.reserve(customerId, item.sku(), item.quantity(), until)) {
            return new CartResult(CartStatus.OUT_OF_STOCK, stock.activeReservations(customerId), null);
        }
        return new CartResult(CartStatus.ADDED, stock.activeReservations(customerId), until);
```

## Timeline

- Sprint 6, [[CHK-9]] (current): Adding a product to the cart reserves that stock for the customer for 15 minutes; if the stock is not free the item is not added (OUT_OF_STOCK). Stock is reserved at add to cart, not at payment.
