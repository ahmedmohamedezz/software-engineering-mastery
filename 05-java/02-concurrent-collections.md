# Concurrent Collections

- Java's **java.util.concurrent** collections exist to solve the scalability bottlenecks of legacy synchronized collections (`Hashtable`, `Vector`, and `Collections.synchronizedMap/List`). while legacy wrappers **lock the entire collection** for every read and write, concurrent collections achieve high throughput using fine-grained locking, CAS, and copy-on-write techniques.

- first, let's compare **synchronized** vs. **concurrent** collections

- sync. collections
  - lock the whole collection in reads / writes
  - reads are blocked if a write is active
  - fail-fast iterators, can throw `ConcurrentModificationException` if modified during iteration
  - forbid `NULL`s. except `SynchronizedMap`

- concurrent collecitons
  - lock buckets, or apply mechanisms like c-o-w / c-a-s
  - reads don't block (**volatile** reads)
  - weakly-consistent / snapshot iterators, neven throw `ConcurrentModificationException`
  - forbid `NULL`s

- `Weakly Consistent Iterators`: They reflect the state of the collection at or since the time the iterator was created. They are guaranteed not to throw **ConcurrentModificationException** and not to traverse any element twice, though they may or may not reflect concurrent updates made after creation.

## Most Common

### ConcurrentHashMap

- Replaces `Hashtable` and `Collections.synchronizedMap()`

- Reads `get()`: Completely lock-free, relying on **volatile** reads

- Writes `put`:
  - If the target bucket is empty, it inserts the node lock-free via **CAS**.
  - If the bucket is occupied (hash collision), it acquires a synchronized lock only on the _head node of that specific bucket_.

> note that single operations are thread-safe. but, check-and-act sequences are not. you MUST use atomic operations

- example

```java
ConcurrentMap<Integer, Integer> cm = new ConcurrentHashMap<>();

// not thread-safe
if (!cm.containsKey(1)) {
    cm.put(1, 0);
}

// thread-safe
cm.computeIfAbsent(1, x -> 0);
```

- when to use: high throughput without blocking the entire map
  - rate limiting
  - in-memory local caches
  - high throughput counters

> spring use it to register singleton beans

- note that `ConcurrentHashMap` doesn't evict keys manually, using it as a cache for un-bounded values (user/order IDs) can cause `OutOfMemoryError`

### CopyOnWriteArrayList and CopyOnWriteArraySet

- Replaces `Vector` and `Collections.synchronizedList()`

- Every mutative operation (`add`, `set`, `remove`) acquires a `ReentrantLock`, copies the entire underlying array into a new array with the modification, and atomically swaps the volatile array reference.

- iterators: Iterates over an **immutable snapshot** of the array at the moment `iterator()` was called. `iterator.remove()` throws `UnsupportedOperationException`

- when to use:
  - Read-heavy, write-rare workloads with small-to-medium datasets (e.g., event listener lists, routing tables, feature flags).

- when to avoid:
  - writes are frequent due to `O(N)` memory allocation and copying overhead.

### BlockingQueue Implementations

- Interfaces that block a thread when trying to dequeue from an empty queue `take()` or enqueue into a full bounded queue `put()`

- examples: `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `SynchronousQueue`, and `DelayQueue`

### Lock Free and Sorted Collections

- `ConcurrentLinkedQueue`: Unbounded, non-blocking FIFO queue using Michael-Scott lock-free CAS algorithms.
  - Best when producers/consumers should never block. Beware: .size() is an `O(N)` traversal, not `O(1)`

- `ConcurrentSkipListMap`, `ConcurrentSkipListSet`: Concurrent equivalents of **TreeMap** and **TreeSet**.
  - Uses a multi-level Skip List with CAS instead of a red-black tree (because rebalancing trees requires locking multiple nodes across subtrees).
  - Provides `O(log N)` average time complexity and sorted ordering.

## Notes

- Iteration + Mutation in `ConcurrentHashMap` vs. `CopyOnWriteArrayList`:
  - Modifying a `CopyOnWriteArrayList` while iterating will **never** show up in the active iterator (snapshot).
  - Modifying a `ConcurrentHashMap` while iterating **might show up** if the modification happens in a bucket the iterator hasn't visited yet (weakly consistent).

- `.size()` Accuracy:
  - In `ConcurrentHashMap`, `size()` (and `mappingCount()`) uses striped `CounterCells` (similar to `LongAdder`) to **avoid contention on a single counter variable**, returning an estimate under concurrent updates rather than locking the entire map

- Why does `ConcurrentHashMap` disallow **null** keys and values?

1. in single-threaded environments, the following code is valid, but in multi-threaded environment, betweet `.get()` and `.containsKey()` another thread can manipulate the map

    ```java
    // what does NULL mean ? absend, or mapped to NULL ?
    User user = cache.get(userName);

    if (user == null) {
      if (cache.containsKey(userName)) {
        // cache hit, but user not in DB
      } else {
        // cache miss
      }
    }
    ```

2. in single-threaded env., `NULL` keys are mapped always to `bucket 0` (handled by a condition). while multi-threaded environments doesn't have that condition directly calling `key.hashCode()`

    > if you want to represent absense of a value in a concurrent HashMap, use `Optional<User>`, or a sentinel `static final Object NULL_SENTINELL = new Object()`

    ```java
    // Option 1: Dedicated sentinel object (Zero extra allocation per lookup)
    private static final Object NULL_SENTINEL = new Object();
    ConcurrentHashMap<String, Object> cache = new ConcurrentHashMap<>();

    cache.put("user_123", NULL_SENTINEL);
    Object result = cache.get("user_123");

    if (result == null) {
        // Cache miss -> query DB
    } else if (result == NULL_SENTINEL) {
        // Cache hit -> user genuinely doesn't exist in DB
    }

    // Option 2: Optional<V> (Cleaner API, slight wrapper overhead)
    ConcurrentHashMap<String, Optional<User>> userCache = new ConcurrentHashMap<>();
    userCache.put("user_123", Optional.empty());
    ```

## Readings

- synchronized collections

- CAS (compare and swap)

- fail-fast vs. weakly-consistent iterators

- ReentrantLock

- BlockingQueue impelemtations

> computeIfAbsent(k, mappingFunction) (Note: The mapping function runs inside the bucket lock—never perform blocking I/O or update other keys inside it, or you risk deadlock).
