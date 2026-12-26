# payment.timeout_backoff

**Current rule** (current, from [[PAY-9]]): When the gateway times out, the next attempt waits: 1 second, then double each time.

- Service: [[payment-service]]
- Code: [`src/main/java/com/shopflow/payment/PaymentService.java` lines 45-50](https://github.com/sudharsan-g/payment-service/blob/758c57390428fbad4fc10501599cd8f9683ef082/src/main/java/com/shopflow/payment/PaymentService.java#L45-L50)
- Recorded from: a merged PR checked by GateMarshal

```java
            } catch (GatewayTimeoutException e) {
                reason = FailureReason.TIMEOUT;
                if (attempt < MAX_ATTEMPTS) {
                    backoff.pause(wait); // 1 s before the 2nd attempt, 2 s before the 3rd
                    wait = wait.multipliedBy(2);
                }
```

## Timeline

- Sprint 6, [[PAY-9]] (current): When the gateway times out, the next attempt waits: 1 second, then double each time.
