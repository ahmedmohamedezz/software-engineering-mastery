# Tricky Questions

- `Collection.of()` methods return **un-modifyable collections**

```java
List<String> fixedList = List.of("A", "B");

// Throws UnsupportedOperationException at runtime
fixedList.add("C");

// Throws NullPointerException immediately upon creation
List<String> withNull = List.of("A", null);
```

> what about Arrays.asList() ?

---

- change collections in `for-each` loop

```java
List<String> items = new ArrayList<>(List.of("KEEP", "DROP", "KEEP"));

// Bug: throws ConcurrentModificationException on the next loop step
for (String item : items) {
    if ("DROP".equals(item)) {
        items.remove(item);
    }
}

// either loop using iterator, or use lst.removeIf()
```

---

- `ConcurrentHashMap` rejects NULLs as a key, or a value

```java
Map<String, String> chm = new ConcurrentHashMap<>();

// Throws NullPointerException
chm.put("key1", null);

// Throws NullPointerException
chm.put(null, "value1");
```

- java checks basic type checks at compile time, and strict types at runtime

- the following code compiles successfully, but throw exception at runtime

```java
Object[] items = new String[2];
items[0] = "OK";
items[1] = 42; // Compiles! Throws ArrayStoreException at runtime
```

- see also, using `List<Integer> rawList` will make a compilation error

```java
List rawList = new ArrayList<Integer>();
rawList.add(100);

List<String> strings = (List<String>) rawList; // Unchecked cast warning, no error yet
String first = strings.get(0); // Throws ClassCastException when casting element to String
```

- the following code will always return **20** (`return/throw` in `finally` block has higher precedence)

```java
try {
        return 10;
} finally {
        return 20; // Bug: silently overrides 10 and hides any thrown exception
}
```

> note that we calling methods on objects if fine at compile-time, but throws NBE at runtime if those objects are NULLs

- calling `.intValue()` on a long with a large value, we only return the first 32 bits as int discarding the rest bits

- when comparing `Long` and `int` using `==` (if the boxed Long is null -> NBE):
  1. java unboxes Long to long
  2. java widen/promote int to long
  3. compare values

- when comparing `Long` and `int` using `boxedLong.equals(intNumber)`:
  1. int is promoted to Integer
  2. return false since the first check is `Integer instanceof Long` is false

> note that 100L.equals(100) is false (Long & Integer)
