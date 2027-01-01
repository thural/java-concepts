# Parallel Streams (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: parallel stream creation, splitting/combining results, ordering, thread safety, stateful lambdas, parallel reductions, `findAny`/`findFirst`, and when parallelism helps or hurts.

---

## 1. Core Concepts & Exam Rules

### A. Creating Parallel and Sequential Streams
* A `Collection` provides both:
  * `stream()` — sequential stream.
  * `parallelStream()` — parallel stream.
* A `Stream` provides:
  * `parallel()` — returns an equivalent parallel stream.
  * `sequential()` — returns an equivalent sequential stream.
  * `isParallel()` — reports whether the stream is currently parallel.
* `parallel()` and `sequential()` return a new stream object; the original stream remains unchanged:
  ```java
  Stream<Integer> s = List.of(1, 2, 3).stream();
  Stream<Integer> p = s.parallel();
  System.out.println(s.isParallel()); // false
  System.out.println(p.isParallel()); // true
  ```
* Streams are single-use regardless of mode; calling `parallel()` on a stream and then using either stream consumes it once.
* If both are called, the **last call wins**:
  ```java
  stream.parallel().sequential(); // sequential
  stream.sequential().parallel(); // parallel
  ```
* Intermediate operations on a parallel stream produce parallel streams; terminal operations generally preserve parallel mode. `Collections`/`Arrays` sources can also be turned into parallel streams via `parallelStream()` or `Arrays.stream(...).parallel()`.
* `Stream.iterate`/`Stream.generate` produce infinite/sequential-oriented sources; `Stream.iterate` can be parallel, but splitting may be poor or impossible for `generate`. Do not use infinite streams with operations requiring all elements.

### B. How Parallel Streams Work
* Parallel streams use the **common `ForkJoinPool`** by default (`ForkJoinPool.commonPool()`), splitting the source and merging partial results.
* During a parallel stream operation, the calling thread participates in processing; the stream is not simply handed off to background threads while the caller waits.
* Parallelism is not guaranteed: a stream may run sequentially when the source cannot split, the stream is small, or the pool has no available workers.
* Stream operations can be decomposed only when the behavior is compatible with splitting and combining:
  * Stateless intermediate operations (`map`, `filter`, `flatMap`) parallelize well.
  * Stateful operations (`sorted`, `distinct`, `limit`, `skip`) may require buffering, merging, or coordination and can reduce parallel benefit.
* A parallel stream's intermediate operations are lazy; terminal operation triggers execution.
* Parallelism is for CPU-bound work. Blocking I/O inside a parallel stream can exhaust the common pool and hurt throughput; use an explicit executor/custom `ForkJoinPool` or another concurrency design instead.

### C. Ordering and Encounter Order
* A stream has an **encounter order** if its source is ordered (for example `List`, `LinkedHashSet`, sorted stream, or array).
* Most stream operations preserve encounter order in their result, even when parallel, but:
  * `forEach` does **not** guarantee encounter order on a parallel stream. It may process elements in any order.
  * `forEachOrdered` processes elements in encounter order, even for parallel streams, but may sacrifice parallelism/performance.
  * `findAny` may return any element in a parallel stream; on a sequential stream it usually returns the first but the API permits any.
  * `findFirst` returns the first element in encounter order when one exists (and is generally constrained/ordered in parallel).
  * `unordered()` removes encounter-order constraints; operations such as `limit`, `skip`, `distinct`, and `collect` may then behave without respect to encounter order. `unordered()` does not itself reorder a sequential stream visibly; it lets the implementation choose.
* `sorted()` on an unordered source imposes encounter order; on a parallel stream, sorting still produces the sorted result but requires combining partial sorted chunks.
* The element type does not need to be `Comparable` unless `sorted()` (without comparator) or order-dependent sorted collections are used.
* `distinct()` uses `equals`/`hashCode` and remains correct in parallel; preserving encounter order may add overhead.

### D. Thread Safety and Side Effects
* Lambdas passed to parallel stream operations may run concurrently on multiple threads. They must be **stateless and side-effect-free** where possible.
* Updating a shared non-thread-safe structure from a lambda can lose updates or corrupt data:
  ```java
  List<Integer> results = new ArrayList<>();
  IntStream.range(0, 1000).parallel().forEach(results::add); // unsafe; size/data may be wrong
  ```
* Prefer terminal operations that produce results (`collect`, `reduce`, `toArray`, `sum`) rather than mutating shared state in `forEach`/`peek`.
* If accumulation into a mutable collection is required, use a thread-safe target (for example `Collections.synchronizedList`, `ConcurrentLinkedQueue`, `ConcurrentHashMap`) or, preferably, `collect` with a proper collector.
* `collect(Collectors.toList())`, `toSet()`, `toMap()`, and `groupingBy()` are safe for parallel streams and combine partial results; they preserve encounter order where applicable (`toList` preserves encounter order).
* A collector's supplier creates per-thread/per-chunk containers, accumulator adds one element, combiner merges partial containers:
  * Collector lambdas must be associative and stateless with respect to shared external state.
  * Mutable accumulation must stay confined to the container supplied for the current chunk.
* `Collectors.toConcurrentMap` / `groupingByConcurrent` use concurrent containers and can improve parallel performance; they do not provide a single global insertion order, and `groupingByConcurrent` has different ordering semantics from `groupingBy`.
* `peek` is intended for debugging; using it to mutate shared state in parallel is unsafe.

### E. Stateful Lambdas and Non-Associative Operations
* A **stateful lambda** depends on mutable state that can change during execution:
  ```java
  List<Integer> seen = new ArrayList<>();
  stream.parallel().map(n -> {
      seen.add(n); // shared mutable state, not thread-safe
      return n * 2;
  }).collect(Collectors.toList());
  ```
* Stateful lambdas make results timing-dependent and can cause race conditions.
* `reduce` requires an **associative** accumulation function:
  ```java
  // Correct: addition is associative
  int sum = numbers.parallelStream().reduce(0, Integer::sum);
  ```
  For `reduce(identity, accumulator, combiner)`:
  * `identity` must be an identity for the operation (for example `0` for sum, `1` for product).
  * `accumulator` is `(partialResult, element) -> newPartialResult`.
  * `combiner` is `(leftPartial, rightPartial) -> combined`.
  * Using a non-associative operation (for example subtraction without care) can give different results depending on chunking.
* For a mutable reduction, use the three-argument `collect(supplier, accumulator, combiner)` or a `Collector`; the accumulator should mutate only the supplied container.
* A parallel reduction can be more expensive than sequential; `reduce`/`collect` with cheap associative operations parallelize well.

### F. Common Parallel Stream Pitfalls
* **Order assumptions with `forEach`:** parallel `forEach` order is unspecified; use `forEachOrdered` when output/insertion order matters.
* **Shared mutable state:** `count++`, adding to an unsynchronized `ArrayList`, or updating a shared non-atomic variable from a lambda is unsafe.
* **Blocking tasks:** calls like `Thread.sleep`, network/database I/O, or waiting on locks inside a parallel stream block common-pool threads.
* **Tiny/simple workloads:** parallel overhead (splitting, task scheduling, merging) can make a tiny stream slower than sequential.
* **`findAny` versus `findFirst`:** `findAny` is designed for parallel streams and may return any matching element; `findFirst` enforces encounter order.
* **Stateful operations:** `sorted`, `distinct`, `limit`, `skip` can require synchronization or buffering; avoid unnecessary stateful operations in hot parallel pipelines.
* **Infinite streams:** `generate`/`iterate` with parallel operations that must consume all elements (or with `sorted`) never finish. Use short-circuit operations like `limit`/`findAny` carefully; parallel splitting of infinite unknown-size sources is limited.
* **Exceptions:** an exception thrown by a lambda in a parallel stream is propagated to the caller (wrapped as appropriate by the pipeline); one element's failure can cancel the operation. Unchecked exceptions are not aggregated into a list by default.
* **`Optional` and nulls:** `findFirst`/`findAny` return `Optional`; streams cannot contain `null` in many operations (`List.of` also disallows null). A `null` from a mapper in a parallel pipeline can cause `NullPointerException`.
* **`sum()`/`average()` on primitives:** use `IntStream`/`LongStream`/`DoubleStream` specializations; their parallel reductions produce the same result for associative arithmetic (floating-point addition can vary slightly with order).

### G. Sequential vs. Parallel Selection
| Scenario | Better choice | Why |
| :--- | :--- | :--- |
| Small collection or cheap per-element work | Sequential | Parallel setup/merge overhead dominates. |
| CPU-heavy transformation over large data | Parallel | Work splits across common-pool threads. |
| Order-sensitive output | Sequential or `forEachOrdered` | Parallel `forEach` order is unspecified. |
| Network/database I/O per element | Dedicated async/concurrent design, not common pool | Blocking common-pool threads can starve other parallel streams. |
| Shared mutable accumulator | `collect` with proper collector or synchronized structure | Side effects race in parallel. |
| Need first matching element in encounter order | `findFirst` (sequential or parallel) | `findAny` has no order guarantee. |

---

### H. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `List.of(1,2).parallelStream().isParallel()` | **Valid output:** `true` | `parallelStream()` creates a parallel stream. |
| `list.stream().parallel().sequential().isParallel()` | **Valid output:** `false` | Last mode-setting call wins. |
| `list.parallelStream().sequential().parallel().isParallel()` | **Valid output:** `true` | Last call is `parallel()`. |
| `s.parallel()` then reuse `s` in another terminal operation | **Runtime Exception** | Stream has already been operated upon or closed: `IllegalStateException`. |
| Parallel `forEach` printing elements | **Output in any order** | `forEach` does not guarantee encounter order, especially in parallel. |
| Parallel `forEachOrdered` printing elements | **Valid output in encounter order** | Preserves encounter order at potential parallel cost. |
| Parallel `findAny()` on a matching stream | **Any matching element** | No encounter-order guarantee; result may vary by run. |
| Parallel `findFirst()` on an ordered stream | **Valid output:** first element in encounter order | Enforces encounter order. |
| Parallel stream `forEach` adds to plain `ArrayList` | **Race condition / corrupt or incomplete list** | `ArrayList.add` is not thread-safe; lost updates possible. |
| Parallel `collect(Collectors.toList())` | **Valid output:** correct elements, encounter order preserved | Collector combines per-thread containers safely. |
| Parallel stream with stateful lambda mutating a shared counter | **Race condition** | Shared mutable state accessed without synchronization/atomicity. |
| Parallel stream `reduce(0, (a, b) -> a - b)` | **Result depends on splitting/associativity** | Subtraction is not associative; prefer associative operations. |
| Parallel stream `reduce(0, Integer::sum)` | **Valid output:** same sum as sequential | Addition is associative and `0` is identity. |
| Parallel stream `collect(supplier, accumulator, combiner)` with combiner not merging containers | **Incorrect/missing elements possible** | Combiner must combine two partial containers correctly. |
| Parallel stream with `sorted()` on large data | **Valid sorted output**; may buffer/merge | Correct but potentially memory/merge overhead. |
| Parallel stream calls `Thread.sleep(...)` in `map` | **Blocks common-pool threads**; degrades other parallel streams | Common pool is shared; avoid blocking work in parallel streams. |
| `Stream.iterate(0, n -> n + 1).parallel().sorted().findAny()` | **Never completes** | Sorting an infinite stream requires all elements/does not terminate. |
| `parallelStream().findAny()` on empty stream | **Valid output:** `Optional.empty()` | No element exists; no exception. |
| `parallelStream().map(x -> { throw new RuntimeException(); }).collect(...)` | **Runtime Exception** propagates to caller | Pipeline failure propagates; other subtasks may be interrupted or skipped. |
| `list.parallelStream().limit(3).collect(Collectors.toList())` on ordered source | **Valid output:** first three elements (encounter order) | `limit` respects encounter order unless stream is unordered. |
| `list.parallelStream().unordered().limit(3)...` | **Three arbitrary elements** | `unordered()` removes encounter-order constraint. |
| `parallelStream().forEach` followed by expecting exact order in tests | **Incorrect assumption / test flakiness** | Parallel `forEach` order is not specified. |
| `parallelStream().collect(Collectors.groupingBy(...))` | **Valid map of grouped results** | Collector supports parallel combination; key/values thread-safe during construction. |
| `Collectors.groupingByConcurrent` with `null` classifier/keys | **Runtime Exception** | Concurrent map rejects null keys; `groupingByConcurrent` requires non-null keys. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creating Parallel Streams and Last-Call-Wins
```java
import java.util.List;
import java.util.stream.Stream;

public class ParallelCreationDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3);

        Stream<Integer> collectionParallel = numbers.parallelStream();
        System.out.println(collectionParallel.isParallel()); // true

        Stream<Integer> fromSequential = numbers.stream().parallel();
        System.out.println(fromSequential.isParallel()); // true

        Stream<Integer> backToSequential = fromSequential.sequential();
        System.out.println(backToSequential.isParallel()); // false

        Stream<Integer> lastWins = numbers.stream().parallel().sequential().parallel();
        System.out.println(lastWins.isParallel()); // true
    }
}
// Output:
// true
// true
// false
// true
```

### B. Parallel vs. `forEachOrdered`
```java
import java.util.List;

public class ForEachOrderDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5);

        // Parallel forEach has no guaranteed order; shown here with forEachOrdered.
        numbers.parallelStream().forEachOrdered(n -> System.out.print(n + " "));
        System.out.println(); // 1 2 3 4 5
    }
}
// Output:
// 1 2 3 4 5
// (Without forEachOrdered, the order of a parallel forEach is unspecified.)
```

### C. Safe Collection with Parallel `collect`
```java
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

public class ParallelCollectDemo {
    public static void main(String[] args) {
        List<Integer> squares = IntStream.rangeClosed(1, 10)
            .parallel()
            .map(n -> n * n)
            .boxed()
            .collect(Collectors.toList());

        System.out.println(squares); // [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
        System.out.println(squares.size()); // 10
    }
}
// Output:
// [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
// 10
```

### D. Shared `ArrayList` Is Unsafe in Parallel
```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

public class UnsafeParallelCollectDemo {
    public static void main(String[] args) {
        List<Integer> results = new ArrayList<>();

        // UNSAFE for parallel execution: multiple threads mutate ArrayList.
        IntStream.range(0, 10_000)
            .parallel()
            .forEach(results::add);

        System.out.println(results.size() <= 10_000); // true
        // The size may be less than 10,000 or the list may be corrupted;
        // never use an unsynchronized mutable accumulator with parallel streams.
    }
}
// Output:
// true
// (size() may be less than 10000 due to lost updates; do not rely on exact result)
```

### E. Safe Parallel Reduction and Combiner
```java
import java.util.List;
import java.util.stream.Collectors;

public class ParallelReduceDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);

        int sum = numbers.parallelStream().reduce(0, Integer::sum);
        System.out.println(sum); // 21

        int product = numbers.parallelStream().reduce(1, (a, b) -> a * b);
        System.out.println(product); // 720

        // Mutable reduction with an explicit combiner.
        List<String> labels = numbers.parallelStream().collect(
            java.util.ArrayList::new,
            (list, n) -> list.add("n" + n),
            (left, right) -> left.addAll(right)
        );
        System.out.println(labels); // [n1, n2, n3, n4, n5, n6]
    }
}
// Output:
// 21
// 720
// [n1, n2, n3, n4, n5, n6]
```

### F. `findFirst` vs. `findAny`
```java
import java.util.List;
import java.util.Optional;

public class FindDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(2, 4, 6, 8);

        Optional<Integer> first = numbers.parallelStream()
            .filter(n -> n > 3)
            .findFirst();
        System.out.println(first.orElse(-1)); // 4

        Optional<Integer> any = numbers.parallelStream()
            .filter(n -> n > 3)
            .findAny();
        System.out.println(any.isPresent()); // true
        // In this run any may print 4, 6, or 8; findAny gives no order guarantee.
    }
}
// Output:
// 4
// true
```

### G. Stateful Lambda Trap
```java
import java.util.List;
import java.util.stream.Collectors;

public class StatefulLambdaDemo {
    public static void main(String[] args) {
        List<Integer> seen = new java.util.ArrayList<>();

        // BAD: mutating shared state during a parallel stream.
        List<Integer> doubled = List.of(1, 2, 3, 4, 5).parallelStream()
            .map(n -> {
                seen.add(n); // race condition; not thread-safe
                return n * 2;
            })
            .collect(Collectors.toList());

        System.out.println(doubled); // [2, 4, 6, 8, 10]
        // Don't use seen.size() for correctness; it can be wrong in parallel.
    }
}
// Output:
// [2, 4, 6, 8, 10]
```

### H. `unordered()` and `limit`
```java
import java.util.List;
import java.util.stream.Collectors;

public class UnorderedDemo {
    public static void main(String[] args) {
        List<Integer> numbers = List.of(1, 2, 3, 4, 5);

        List<Integer> orderedLimit = numbers.parallelStream()
            .limit(3)
            .collect(Collectors.toList());
        System.out.println(orderedLimit); // [1, 2, 3]

        List<Integer> unorderedLimit = numbers.parallelStream()
            .unordered()
            .limit(3)
            .collect(Collectors.toList());
        System.out.println(unorderedLimit.size()); // 3
        // Contents may be any three elements because encounter order is removed.
    }
}
// Output:
// [1, 2, 3]
// 3
```

### I. Runtime Trap: Reusing a Stream
```java
import java.util.List;
import java.util.stream.Stream;

public class StreamReuseDemo {
    public static void main(String[] args) {
        Stream<Integer> stream = List.of(1, 2, 3).parallelStream();

        long count = stream.count();
        System.out.println(count); // 3

        // Runtime trap: reusing the same stream throws
        // IllegalStateException: stream has already been operated upon or closed
        // stream.count();
    }
}
// Output:
// 3
```

### J. Parallel Grouping with `groupingBy`
```java
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class ParallelGroupingDemo {
    public static void main(String[] args) {
        List<String> words = List.of("apple", "banana", "avocado", "berry", "cherry");

        Map<Character, List<String>> byFirst = words.parallelStream()
            .collect(Collectors.groupingBy(w -> w.charAt(0)));

        System.out.println(byFirst.get('a').size()); // 2
        System.out.println(byFirst.get('b').size()); // 2
        System.out.println(byFirst.get('c').size()); // 1
    }
}
// Output:
// 2
// 2
// 1
```
