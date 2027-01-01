# Working with Streams (OCP Java SE 21 | 1Z0-830)

**Chapter 10: Streams** | Scope: Stream pipeline model, sources, intermediate and terminal operations, laziness, infinite streams, and stream traps.

---

## 1. Core Concepts & Exam Rules

### A. Stream Pipeline Model
* A stream pipeline consists of:
  1. **Source** — where elements come from (collection, array, `Stream.of`, generator, etc.).
  2. **Intermediate operations** — zero or more lazy operations returning another stream (`filter`, `map`, `sorted`, etc.).
  3. **Terminal operation** — exactly one operation that triggers processing and produces a result or side effect (`collect`, `count`, `forEach`, `reduce`, etc.).
* **Streams are lazy:** Intermediate operations do not run until a terminal operation is invoked.
* **Single use:** A stream can be consumed only once. Reusing a stream after a terminal operation throws `IllegalStateException`.
* **Streams do not store elements:** They pipeline data from a source and do not modify the source collection themselves.
* **Returned values:** Intermediate operations return a new stream; they do not mutate the original stream object.

### B. Creating Streams
| Source | Example |
| :--- | :--- |
| Collection | `list.stream()`, `map.keySet().stream()`, `collection.parallelStream()` |
| Array | `Arrays.stream(array)` |
| Values | `Stream.of("a", "b", "c")`, `Stream.ofNullable(value)` (Java 9) |
| Empty | `Stream.empty()` |
| Infinite generator | `Stream.generate(() -> "x")` |
| Infinite/finite iteration | `Stream.iterate(seed, next)`, `Stream.iterate(seed, hasNext, next)` (Java 9) |
| Concatenation | `Stream.concat(firstStream, secondStream)` |
| Primitive streams | `IntStream.range(1, 5)`, `IntStream.of(1, 2, 3)`, `LongStream`, `DoubleStream` |

* `Stream.ofNullable(null)` returns an empty stream; `Stream.of((String) null)` creates a one-element stream containing `null`.
* `Stream.iterate(seed, next)` is infinite unless combined with a short-circuit operation or its 3-argument finite form.
* `Stream.concat` returns a combined stream; it is lazy like other intermediate operations.

### C. Common Intermediate Operations
| Operation | Behavior | Exam Notes |
| :--- | :--- | :--- |
| `filter(Predicate)` | Keeps elements matching predicate. | Lazy. |
| `map(Function)` | Transforms each element one-to-one. | Lazy; mapper may return `null`, producing a null stream element. |
| `flatMap(Function)` | Maps each element to a stream and flattens all resulting streams. | One-to-many replacement; avoids nested streams. |
| `distinct()` | Removes duplicates using `equals`/`hashCode`. | Stateful; preserves encounter order for ordered streams. |
| `sorted()` / `sorted(Comparator)` | Sorts natural order or by comparator. | Stateful; natural order fails at runtime with `ClassCastException` for non-`Comparable` elements. |
| `peek(Consumer)` | Performs an action as elements pass through. | Intended for debugging; may not see all elements when later operations short-circuit. |
| `limit(long n)` | Truncates to at most `n` elements. | Short-circuiting; negative `n` throws `IllegalArgumentException`. |
| `skip(long n)` | Discards the first `n` elements. | Negative `n` throws `IllegalArgumentException`. |
| `takeWhile(Predicate)` | Keeps the longest prefix matching predicate; stops at first failure. | Java 9; on ordered streams prefix behavior is deterministic. |
| `dropWhile(Predicate)` | Drops prefix matching predicate; includes first failing element and all after it. | Java 9; on ordered streams prefix behavior is deterministic. |
| `mapToInt` / `mapToLong` / `mapToDouble` | Converts to primitive stream. | See primitive streams notes. |
| `mapToObj` | Converts primitive stream to object stream. | Used on primitive streams. |

* **Short-circuiting intermediate operations:** `limit`, `takeWhile`, and (in primitive streams) operations combined with terminal short-circuits can prevent later elements from being processed.
* **`takeWhile` vs. `filter`:** `filter` checks every element; `takeWhile` stops at the first false result and excludes that element and all later elements.
* **`dropWhile` vs. `filter`:** `dropWhile` drops only the prefix matching the predicate; once an element fails, it and all later elements are retained even if they match later.

### D. Terminal Operations
| Operation | Return / Behavior |
| :--- | :--- |
| `forEach(Consumer)` | Performs action for each element; order not guaranteed for parallel streams. |
| `forEachOrdered(Consumer)` | Processes in encounter order for ordered streams (including parallel). |
| `count()` | Returns `long` number of elements (may short-circuit for sized sources). |
| `collect(Collector)` | Accumulates elements into a collection, map, string, etc. |
| `reduce(BinaryOperator<T>)` | Returns `Optional<T>`; empty stream yields `Optional.empty()`. |
| `reduce(T identity, BinaryOperator<T>)` | Returns accumulated `T`; empty stream returns `identity`. |
| `reduce(U identity, BiFunction<U, ? super T, U>, BinaryOperator<U>)` | General reduction with identity, accumulator, and combiner for parallel execution. |
| `min(Comparator)` / `max(Comparator)` | Return `Optional<T>`; empty stream yields `Optional.empty()`. |
| `findFirst()` / `findAny()` | Return `Optional<T>`; short-circuiting. |
| `anyMatch` / `allMatch` / `noneMatch` | Return `boolean`; short-circuiting. |
| `toArray()` / `toArray(IntFunction<A[]>)` | Returns an object array. |
| `toList()` | Returns an unmodifiable `List<T>` (Java 16). |

* **Match behavior on empty stream:** `anyMatch` returns `false`, `allMatch` returns `true`, and `noneMatch` returns `true`.
* **Reduction associativity:** The accumulation function should be associative and stateless for predictable parallel results.
* **Terminal operations consume the stream:** Calling another operation after a terminal operation is a runtime error.
* **`findFirst` vs. `findAny`:** `findFirst` respects encounter order for ordered streams; `findAny` is free to return any element, especially useful with parallel streams.

### E. Infinite Streams and Short-Circuiting
* Infinite sources (`Stream.generate`, two-argument `Stream.iterate`) must be paired with a short-circuiting operation such as `limit`, `takeWhile`, `findFirst`, `anyMatch`, or `noneMatch`.
* Calling `collect`, `count`, `forEach`, or `reduce` on an infinite stream without a limit never completes.
* `Stream.iterate(seed, hasNext, next)` stops when `hasNext` returns `false`; it is finite when the predicate eventually fails.
* Operations are evaluated lazily, so exceptions or side effects in `map`/`filter`/`peek` might not occur if short-circuiting stops before those elements.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Stream.of("a", "b").filter(s -> false).count()` | **Valid output:** `0` | Filter removes all elements. |
| `Stream.of("a", "b").map(String::toUpperCase).toList()` | **Valid output:** `[A, B]` | `map` transforms each element. |
| `Stream.of("a", "bb").mapToInt(String::length).sum()` | **Valid output:** `3` | Converts to `IntStream`, then sums. |
| `Stream.of(List.of("a"), List.of("b", "c")).flatMap(List::stream).count()` | **Valid output:** `3` | Flattens nested lists into one stream. |
| `Stream.of("b", "a", "b").distinct().sorted().toList()` | **Valid output:** `[a, b]` | Removes duplicate, then sorts. |
| `Stream.of("a", "b", "c", "d").takeWhile(s -> !s.equals("c")).toList()` | **Valid output:** `[a, b]` | Stops before first element failing predicate. |
| `Stream.of("a", "b", "c", "d").dropWhile(s -> !s.equals("c")).toList()` | **Valid output:** `[c, d]` | Drops prefix until first element passing predicate. |
| `Stream.of(1, 2, 3).limit(2).toList()` | **Valid output:** `[1, 2]` | Keeps first two elements. |
| `Stream.of(1, 2, 3).skip(1).toList()` | **Valid output:** `[2, 3]` | Skips one element. |
| `Stream.of(1, 2, 3).limit(-1)` | **Runtime Exception** | `IllegalArgumentException`; limit must be non-negative. |
| `Stream.of(1, 2, 3).skip(-1)` | **Runtime Exception** | `IllegalArgumentException`; skip count must be non-negative. |
| `Stream<String> s = Stream.of("a"); s.count(); s.count();` | **Runtime Exception** | `IllegalStateException`; stream already operated upon. |
| `Stream.of("a").peek(System.out::println);` | **Valid; no output** | Intermediate operation is lazy and no terminal operation was called. |
| `Stream.of("a", "b").peek(System.out::println).findFirst()` | **Valid; prints only `a`** | `findFirst` short-circuits after the first element. |
| `Stream.of(1, 2, 3).reduce((a, b) -> a + b)` | **Valid output:** `Optional[6]` | No identity; returns `Optional<T>`. |
| `Stream.<Integer>empty().reduce((a, b) -> a + b)` | **Valid output:** `Optional.empty` | Empty stream with no identity yields empty optional. |
| `Stream.of(1, 2, 3).reduce(0, (a, b) -> a + b)` | **Valid output:** `6` | Identity is returned for empty streams. |
| `Stream.<Integer>empty().reduce(0, (a, b) -> a + b)` | **Valid output:** `0` | Identity value `0`. |
| `Stream.of(1, 2, 3).min(Integer::compareTo)` | **Valid output:** `Optional[1]` | Returns optional minimum. |
| `Stream.<Integer>empty().max(Integer::compareTo)` | **Valid output:** `Optional.empty` | No elements to compare. |
| `Stream.of(1, 2, 3).anyMatch(n -> n > 2)` | **Valid output:** `true` | At least one element matches. |
| `Stream.<Integer>empty().allMatch(n -> false)` | **Valid output:** `true` | Vacuously true for empty stream. |
| `Stream.<Integer>empty().anyMatch(n -> true)` | **Valid output:** `false` | No elements can match. |
| `Stream.of(new Object(), new Object()).sorted().toList()` | **Runtime Exception** | `ClassCastException`; elements are not `Comparable`. |
| `Stream.of("b", "a").sorted(Comparator.reverseOrder()).toList()` | **Valid output:** `[b, a]` | Custom comparator sorting. |
| `Stream.of(1, 2, 3).map(n -> null).count()` | **Valid output:** `3` | `map` permits null elements. |
| `Stream.iterate(1, n -> n + 1).limit(5).toList()` | **Valid output:** `[1, 2, 3, 4, 5]` | Infinite iterate bounded by `limit`. |
| `Stream.iterate(1, n -> n < 6, n -> n + 1).toList()` | **Valid output:** `[1, 2, 3, 4, 5]` | Three-argument iterate stops when `hasNext` is false. |
| `Stream.generate(() -> 7).limit(3).toList()` | **Valid output:** `[7, 7, 7]` | Infinite generator bounded by `limit`. |
| `Stream.generate(() -> 7).count()` | **Never completes** | Infinite stream without a short-circuit operation. |
| `Stream.of("a", "b").collect(Collectors.joining("-"))` | **Valid output:** `a-b` | Basic collector operation. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Basic Pipeline: Source, Intermediate, Terminal
```java
import java.util.List;

public class StreamPipelineDemo {
    public static void main(String[] args) {
        List<String> names = List.of("Charlie", "Alice", "Bob", "Anna");

        List<String> result = names.stream()
            .filter(name -> name.length() > 3)
            .map(String::toUpperCase)
            .sorted()
            .toList();

        System.out.println(result); // [ALICE, ANNA, CHARLIE]
    }
}
```

### B. Laziness and Short-Circuiting
```java
import java.util.Optional;
import java.util.stream.Stream;

public class StreamLazinessDemo {
    public static void main(String[] args) {
        Stream<String> pipeline = Stream.of("a", "b", "c")
            .peek(value -> System.out.println("peek: " + value))
            .filter(value -> !value.equals("b"));

        System.out.println("before terminal");
        Optional<String> first = pipeline.findFirst();
        System.out.println(first.get());
        // Output:
        // before terminal
        // peek: a
        // a

        Optional<Integer> safe = Stream.of(1, 0, 2)
            .map(n -> 10 / n)
            .findFirst();
        System.out.println(safe.get()); // 10: later elements are not evaluated
    }
}
```

### C. Reduction, Matching, and Optional Results
```java
import java.util.List;
import java.util.stream.Stream;

public class StreamTerminalDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(3, 1, 4, 2);

        System.out.println(numbers.stream().reduce(Integer::sum)); // Optional[10]
        System.out.println(numbers.stream().reduce(0, Integer::sum)); // 10
        System.out.println(numbers.stream().min(Integer::compareTo)); // Optional[1]
        System.out.println(numbers.stream().max(Integer::compareTo)); // Optional[4]
        System.out.println(numbers.stream().anyMatch(n -> n > 3)); // true
        System.out.println(Stream.<Integer>empty().allMatch(n -> false)); // true
        System.out.println(Stream.<Integer>empty().noneMatch(n -> true)); // true
    }
}
```

### D. `iterate`, `generate`, `takeWhile`, and `dropWhile`
```java
import java.util.stream.Stream;

public class StreamCreationDemo {
    public static void main(String[] args) {
        System.out.println(Stream.iterate(1, n -> n + 1).limit(5).toList());
        // [1, 2, 3, 4, 5]

        System.out.println(Stream.iterate(1, n -> n < 6, n -> n + 1).toList());
        // [1, 2, 3, 4, 5]

        System.out.println(Stream.generate(() -> 7).limit(3).toList());
        // [7, 7, 7]

        System.out.println(Stream.of(1, 2, 3, 4, 1).takeWhile(n -> n < 4).toList());
        // [1, 2, 3]

        System.out.println(Stream.of(1, 2, 3, 4, 1).dropWhile(n -> n < 4).toList());
        // [4, 1]

        System.out.println(Stream.ofNullable(null).count()); // 0
    }
}
```

### E. Edge Cases and Stream Traps
```java
import java.util.stream.Stream;

public class StreamTraps {
    public static void main(String[] args) {
        // Intermediate operation without terminal: no work is performed
        Stream.of("a").peek(System.out::println);

        // Reusing a stream
        Stream<String> reused = Stream.of("a", "b");
        reused.count();
        // reused.count(); // IllegalStateException: stream has already been operated upon or closed

        // Negative limit/skip: compiles, throws IllegalArgumentException at runtime
        // Stream.of(1, 2, 3).limit(-1);
        // Stream.of(1, 2, 3).skip(-1);

        // Natural sorting on non-Comparable elements
        // Stream.of(new Object(), new Object()).sorted().toList(); // ClassCastException

        // Infinite stream without short-circuit: never finishes
        // Stream.generate(() -> 7).count();

        // map allows null; it does not produce an empty stream
        System.out.println(Stream.of(1, 2, 3).map(n -> null).count()); // 3

        Stream.of(1, 0, 2).map(n -> 10 / n).findFirst()
            .ifPresent(value -> System.out.println(value)); // 10

        // Stream.of(1, 0).map(n -> 10 / n).toList(); // ArithmeticException
    }
}
```
