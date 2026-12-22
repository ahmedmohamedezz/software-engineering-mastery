# Spring

## Transactions

### Self Invocation

- self invokations break proxy-based annotations like `@Transactional`, `@Cacheable`, `@Async`

```java
@Service
public class OrderService {

    public void placeOrder() {
        // Bypassed: calls 'this' directly, so @Transactional and REQUIRES_NEW are skipped
        this.auditLog();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)  // Trx. T2
    public void auditLog() {
        // ...
    }
}
```

- now, `auditLog()` execute within the calling method trx `T1`. if `T1` rolled back (order failed), the log messages will also be rolled back breaking audit

- to solve this problem, either move the `auditLog()` in another service, or self-invoke the `OrderService` using `@Lazy`

### Transaction Propagation

- trx. propagation defines how a **transactional method** behaves when called while a trx. is already active, or no trx exists

- `REQUIRED`: default, joins the existing if any, otherwise create a new one

- `REQUIRES_NEW`: always suspends the current, and start a **new indenpendent one**. useful for audit and failure records

- `SUPPORTS`: join the active trx if any, otherwise run a non-trx mode

- `NOT_SUPPORTED`: suspend the active trx if any, and **always** execute in non-trx. mode

- `MANDATORY`: requires an active trx. or throw `IllegalTransactionStateException`

- `NEVER`: requires **no** active trx. or throw `IllegalTransactionStateException`

- `NESTED`: allow partial rollback within an outer trx if any, or create a new one
