# Hashing and Collections

## Hashing

- in this part, we'll explore how java handles hashing in hash-based collections like `HashMap`, `LinkedHashMap`, `HashSet`, `LinkedHashSet`

- first of all, any object used with such collections must override **both** `equals()`, and `hashCode()`

- java maintain a **buckets array** lazily on `put()` operations
  - it **doubles** the array size, when the filled buckets reaches a **threshold**

- when we need to find/insert an object, here is the flow:
  - java calls `obj.hashCode()` to get a hash integer
  - from that hash, it determines the bucket index (bit operations on the hash)
  - after limiting the buckets, use `obj.equals(obj2)` on elements of that bucket

- in case of **collision**, elements within the same bucket are stored in `LinkedList` initially, and converted to `red-black tree` when the list size exceeds a **threshold**

> hash based collections allow only 1 NULL element to be inserted (and not all concurrent-hash collections)

- don't change fields of `hashCode()` after inserting a key

## Collections

- The Collections Framework separates contracts (interfaces) from data structures (implementations).

- Most core interfaces extend `Collection` (except **Map**, which is a parallel hierarchy for key-value pairs), and all share `Iterable`

### Core Interfaces and Key Implementations

#### List

- ordered seq, allows duplicates and index access

- implementation: `Object[]`, or list of `Node`s

- `ArrayList`: resizable array, O(1) access and end insertions, O(n) shifts

- `LinkedList`: doubly linked-list, O(1) insertion/deletion with a know node/itr, O(n) index lookup
  - higher memory overhead per node

#### Set

- no duplicates (determined by `equals()`, and `hashCode()`)

- `HashSet`: uses **HashMap**, O(1) operations

- `LinkedHashSet`: **HashSet** + **doubly linked list** to preserve insertion order

- `TreeSet`: **NavigableSet** (red black tree), O(log(n)) operations
  - can't contain NULLs

#### Queue / Deque

- FIFO queue (offer/poll/peek) or double-ended queue (Deque) supporting both ends

- `ArrayDeque` is preferred over `Stack`

- `ArrayDeque`: Resizable circular array. Fast O(1) operations at both ends. no null elements

- `PriorityQueue`: Binary min-heap by default. O(log n) insert/poll; O(1) peek at smallest/highest-priority element; head is ordered, not full iteration.

### Map

- maps unique keys -> values

- `HashMap`: Hash table with linked nodes / tree bins. Average O(1) get/put

- `LinkedHashMap`: Preserves insertion order (or access order when configured, useful for simple caches)

- `TreeMap`: **NavigableSet** (red black tree), O(log(n)) operations

---

## Readings

- NULL behavior in collections / concurrent-collections
