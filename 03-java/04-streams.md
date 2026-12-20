# Streams

- A Stream is a sequence of elements supporting sequential or parallel aggregate operations

- Streams do not **mutate** (modify) their source collection and are **lazy** until a _terminal operation_ triggers execution

## Stream Operations Categories

- `Source`: create a stream from a collection (`Arrays.stream()`, `list.stream()`)

- `Intermediate`: lazy op., returns a stream (`filter(Predicate)`, `map(Function)`, `sorted()`, `distinct()`, `limit()`, `skip()`)

- `Terminal`: eager op., produce a result, or side-effect (`collect()`, `toList()`, `forEach()`)

> note that on a single stream, we can call atmost 1 terminal operation. or `IllegalStateException` will be thrown

---

### Readings

- functional interfaces

- `Collection.forEach()`, `Stream.forEach()`
