# Exception Handling

- All throwable problems in Java inherit from `Throwable`, which splits into two main branches: `Error`, and `Exception`

## Errors and Exceptions

- `Error`s describe catastrophic situations, that the app **can't catch** or **recover from** like `OutOfMemoryError` (heap is filled), `StackOverflowError`

- `Exception`s describe recoverable situations, is either **checked**, or **un-checked**

### Checked Exceptions

- predictable external/recoverable conditions (JVM-level, or env. failures)

- **compilers** _enforce_ handling them either by `try-catch`, or let the method _signature_ `throws` that error

- examples:
  - `IOException`
  - `SQLException`

### Unchecked Exceptions

- describe programming/state mistakes happen at runtime, hierarchy starts by `RuntimeException` which extends `Exception`

- **optional** to be caught, and doesn't require `throws`

- examples:
  - `NullPointerException`
  - `IndexOutOfBoundsException`
  - `ArithmeticException`
  - `IllegalArgumentException`

## Try With Resources

- in java, any object that implements `AutoClosable` interface will be closed automatically using `try-with-resources` in all cases (sucees/failure)

```java
try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
    return reader.readLine();
} // reader.close() is called automatically here
```

> if an exception is throws within the try block, and another while automatically closing the resource. the try exception will be the main thrown one, and the other is attached as a **suppressed exception** on it

## Multiple Catches

- you can define multiple **catch** blocks after a single **try** block after following these rules:
  - most specific first (subclass before superclass)
  - if many exceptions are caught in the same catch block, they must be **disjoint** (no in the same branch in exc. hierarchy)

- if a superclass is caught before a subclass -> code won't compile (catch block is unreachable)

```java
catch (ExcA | ExcB e) {
  // e is implicit final (cannot be re-assigned)
  // exc A & B must not be parent/child of each other
}
```

---

## Readings

- what is stored in Stack vs. Heap?

- suppressed exceptions
