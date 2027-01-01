# Advanced Stream Pipelines (OCP Java SE 21 | 1Z0-830)

**Chapter 10: Streams** | Scope: Collectors, grouping/partitioning, reduction, `teeing`, parallel stream basics, and advanced pipeline traps.

---

## 1. Core Concepts & Exam Rules

### A. Collectors and `collect`
* `collect(Collector)` is a terminal operation that accumulates stream elements into a result.
* Common `Collectors` factories:
  * **Collections:** `toList()`, `toSet()`, `toCollection(Supplier)`, `toMap(...)`.
  * **Strings:** `joining()`, `joining(delimiter)`, `joining(delimiter, prefix, suffix)`.
  * **Numeric:** `counting()`, `summingInt`, `summingLong`, `summingDouble`, `averagingInt`, `averagingLong`, `averagingDouble`, `summarizingInt`, `summarizingLong`, `summarizingDouble`.
  * **Grouping:** `groupingBy(classifier)`, `groupingBy(classifier, downstream)`, `groupingBy(classifier, mapFactory, downstream)`.
  * **Partitioning:** `partitioningBy(predicate)`, `partitioningBy(predicate, downstream)`.
  * **Composition:** `mapping(function, downstream)`, `filtering(predicate, downstream)` (Java 9), `collectingAndThen(downstream, finisher)`, `reducing(...)`.
  * **Combined results:** `teeing(downstream1, downstream2, merger)` (Java 12).
* **`Collectors.joining`:** Requires a stream of `CharSequence`/`String` elements; wrapping with `map(Object::toString)` is needed for other element types.
* **`Collectors.toMap`:** Takes key mapper and value mapper; duplicate keys throw `IllegalStateException` unless a merge function is provided. A `null` value produced by the value mapper causes `NullPointerException` in the standard implementation.
* **`Collectors.groupingBy`:** Default returns `Map<K, List<T>>` using an unspecified-order `HashMap`. Duplicate/group values are collected according to the downstream collector. A classifier returning `null` throws `NullPointerException`; use the map-factory overload with `LinkedHashMap`/`TreeMap` for deterministic ordering.
* **`Collectors.partitioningBy`:** Always returns a `Map<Boolean, ...>` containing both `true` and `false` keys, even when one or both partitions are empty.
* **`Collectors.counting()`** returns `Long` values, not `Integer`.
* **`Collectors.mapping`/`filtering`:** Downstream collectors transform/filter elements before the final collector; they avoid a separate `map`/`filter` stage when used inside `groupingBy`/`partitioningBy`.
* **`collectingAndThen`:** Applies a finishing function to the collector's result (for example, `List::copyOf` to produce an unmodifiable list).
* **`teeing`:** Runs two collectors on the same stream and combines their results with a `BiFunction` in one pass.

### B. `Stream.toList()` vs. `collect(Collectors.toList())`
* `Stream.toList()` (Java 16) returns an **unmodifiable** `List<T>`.
* `collect(Collectors.toList())` typically returns a mutable `ArrayList` in standard implementations; future JDK implementations are not guaranteed to use a specific mutable type.
* `Stream.toList()` may contain `null` elements; `List.of`/`copyOf` reject `null`.
* Both are terminal operations and consume the stream.

### C. Reduction and Mutable Reduction
* **`reduce`** is an immutable-style reduction:
  * `reduce(BinaryOperator<T>)` returns `Optional<T>`; empty stream yields `Optional.empty()`.
  * `reduce(T identity, BinaryOperator<T>)` returns `T`; empty stream returns `identity`.
  * `reduce(U identity, BiFunction<U, ? super T, U> accumulator, BinaryOperator<U> combiner)` supports parallel reduction with a result type different from the element type.
* **`collect` is mutable reduction:** It accumulates into a mutable container (for example, `ArrayList`, `StringBuilder`, or `HashMap`).
* **Three-argument `collect`:** `collect(Supplier<R> supplier, BiConsumer<R, ? super T> accumulator, BiConsumer<R, R> combiner)` creates containers per partition and combines them in parallel.
* **Associativity:** Accumulator and combiner functions must be associative, non-interfering, and stateless for correct parallel execution.
* **Identity requirements:** For three-argument `reduce`, the identity must be an identity for the accumulator and combiner; avoid shared mutable identity objects.
* **`Collectors.reducing`** wraps reduction logic as a collector; `mapping`/`filtering` can feed it transformed elements.

### D. `flatMap` and `mapMulti`
* **`flatMap`:** Maps each element to a stream and concatenates the resulting streams into one stream.
  * Example: `streamOfLists.flatMap(List::stream)`.
  * Mapper must return a stream; flattening is lazy.
* **`mapMulti` (Java 16):** Replaces one element with zero or more elements using a `BiConsumer<T, Consumer<R>>`.
  * `consumer.accept(value)` emits elements.
  * Can avoid creating intermediate `Stream` instances for simple one-to-many expansions.
  * Like `flatMap`, it is an intermediate operation and remains lazy.

### E. Parallel Stream Basics
* Create with `collection.parallelStream()` or `stream.parallel()`; switch back with `sequential()`; check with `isParallel()`.
* Parallel streams commonly execute using `ForkJoinPool.commonPool()` and split work across threads.
* **Ordering:** `forEach` does not guarantee encounter order in parallel streams. `forEachOrdered` preserves encounter order for ordered streams at a performance cost. `findAny` may return any element; `findFirst` respects encounter order for ordered streams.
* **Safety rules:**
  * Do not mutate shared non-thread-safe collections from parallel lambdas (for example, `parallelStream().forEach(list::add)`).
  * Lambdas should be stateless and side-effect-free.
  * Use `collect`/`reduce` rather than shared mutable accumulators for parallel results.
* **Not always faster:** Parallel overhead, boxing, splitting cost, and stateful operations (`sorted`, `distinct`, `limit`, `skip`) can make parallel streams slower or more expensive than sequential streams.
* **Collectors and parallel:** `groupingByConcurrent` and `toConcurrentMap` are concurrent variants; standard collectors may still work but require associative/combiner-safe operations. `Collectors.toMap` should have a merge function if keys can collide.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Stream.of("a", "b").collect(Collectors.joining("-"))` | **Valid output:** `a-b` | Delimiter-joined string. |
| `Stream.of("a", "b").collect(Collectors.joining(", ", "[", "]"))` | **Valid output:** `[a, b]` | Prefix, delimiter, suffix. |
| `Stream.<String>empty().collect(Collectors.joining(", "))` | **Valid output:** `""` | Empty join yields empty string. |
| `Stream.of(1, 2).collect(Collectors.joining(", "))` | **Compiler Error** | `joining` requires `CharSequence` elements, not `Integer`. |
| `Stream.of(1, 2, 3).collect(Collectors.counting())` | **Valid output:** `3` (as `Long`) | `counting()` returns `Collector<T,?,Long>`. |
| `Stream.of(1, 2, 3).collect(Collectors.summingInt(n -> n))` | **Valid output:** `6` | Sum as `Integer`. |
| `Stream.of(1, 2, 3).collect(Collectors.averagingInt(n -> n))` | **Valid output:** `2.0` | Average as `Double`. |
| `Stream.<Integer>empty().collect(Collectors.averagingInt(n -> n))` | **Valid output:** `0.0` | Empty numeric collector yields `0.0`. |
| `Stream.of("a", "bb").collect(Collectors.toMap(s -> s, String::length))` | **Valid:** map containing `a=1`, `bb=2` | Keys are unique; map iteration order unspecified. |
| `Stream.of("a", "a").collect(Collectors.toMap(s -> s, s -> s))` | **Runtime Exception** | `IllegalStateException: Duplicate key`. |
| `Stream.of("a", "a").collect(Collectors.toMap(s -> s, s -> s, (x, y) -> x))` | **Valid:** one mapping `a=a` | Merge function resolves duplicate key. |
| `Stream.of("a").collect(Collectors.toMap(s -> s, s -> null))` | **Runtime Exception** | `NullPointerException`; standard `toMap` rejects null values. |
| `Stream.of("a", "bb").collect(Collectors.groupingBy(String::length))` | **Valid:** map `1 -> [a]`, `2 -> [bb]` | Default downstream collects lists. |
| `Stream.of("a", "bb").collect(Collectors.groupingBy(String::length, Collectors.counting()))` | **Valid:** map `1 -> 1L`, `2 -> 1L` | Downstream counts as `Long`. |
| `Stream.of("a", "bb").collect(Collectors.groupingBy(s -> null))` | **Runtime Exception** | `NullPointerException`; classifier cannot return null key. |
| `Stream.of("a", "bb").collect(Collectors.groupingBy(String::length, Collectors.mapping(s -> s.toUpperCase(), Collectors.toList())))` | **Valid:** lists of uppercased names | Downstream mapping transforms group values. |
| `Stream.of(1, 2, 3, 4).collect(Collectors.partitioningBy(n -> n % 2 == 0))` | **Valid:** map with both `true` and `false` keys | Partition key is always `Boolean`. |
| `Stream.<Integer>empty().collect(Collectors.partitioningBy(n -> n > 0)).size()` | **Valid output:** `2` | Empty partition map still has both keys. |
| `Stream.of(1, 2, 3).collect(Collectors.partitioningBy(n -> n > 1, Collectors.counting()))` | **Valid:** `true -> 2L`, `false -> 1L` | Downstream collector applied per partition. |
| `Stream.of(1, 2, 3, 4).collect(Collectors.teeing(Collectors.counting(), Collectors.summingInt(n -> n), (c, s) -> c + ":" + s))` | **Valid output:** `4:10` | Two collectors combined in one pass. |
| `Stream.of(1, 2, 3).collect(Collectors.collectingAndThen(Collectors.toList(), List::copyOf))` | **Valid:** immutable list `[1, 2, 3]` | Finisher transforms mutable result to immutable list. |
| `Stream.of(1, 2, 3).toList().add(4)` | **Runtime Exception** | `UnsupportedOperationException`; `Stream.toList()` is unmodifiable. |
| `Stream.of(1, 2, 3).collect(Collectors.toList()).add(4)` | **Valid in standard implementations:** `[1, 2, 3, 4]` | `Collectors.toList()` commonly produces mutable `ArrayList`. |
| `Stream.of(1, 2, 3).reduce(0, (a, b) -> a + b)` | **Valid output:** `6` | Identity reduction. |
| `Stream.<Integer>empty().reduce((a, b) -> a + b)` | **Valid output:** `Optional.empty` | No identity; returns optional. |
| `Stream.of(1, 2, 3).parallel().forEach(System.out::println)` | **Valid; order not guaranteed** | Parallel `forEach` does not preserve encounter order. |
| `Stream.of(1, 2, 3).parallel().forEachOrdered(System.out::println)` | **Valid output:** `1`, `2`, `3` in encounter order | Ordered parallel terminal operation. |
| `Stream.of(1, 2, 3).parallel().sequential().isParallel()` | **Valid output:** `false` | `sequential()` switches pipeline back to sequential. |
| `IntStream.range(0, 1000).parallel().forEach(sharedList::add)` | **Unsafe; result not reliable** | `ArrayList` is not thread-safe; race conditions/lost updates possible. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Grouping and Partitioning
```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

record Employee(String department, String name, int salary) { }

public class CollectorsGroupingDemo {
    public static void main(String[] args) {
        List<Employee> staff = List.of(
            new Employee("Engineering", "Alice", 120),
            new Employee("Sales", "Bob", 90),
            new Employee("Engineering", "Cara", 110)
        );

        Map<String, Long> countsByDept = staff.stream()
            .collect(Collectors.groupingBy(
                Employee::department,
                TreeMap::new,
                Collectors.counting()
            ));
        System.out.println(countsByDept); // {Engineering=2, Sales=1}

        Map<String, List<String>> namesByDept = staff.stream()
            .collect(Collectors.groupingBy(
                Employee::department,
                LinkedHashMap::new,
                Collectors.mapping(Employee::name, Collectors.toList())
            ));
        System.out.println(namesByDept); // {Engineering=[Alice, Cara], Sales=[Bob]}

        Map<Boolean, Long> highPaidCounts = staff.stream()
            .collect(Collectors.partitioningBy(
                employee -> employee.salary() >= 100,
                Collectors.counting()
            ));
        System.out.println(highPaidCounts); // {false=1, true=2}
        System.out.println(highPaidCounts.get(true)); // 2
    }
}
```

### B. Joining, `toMap`, and Merge Functions
```java
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class CollectorsMapDemo {
    public static void main(String[] args) {
        List<String> names = List.of("Alice", "Bob", "Cara");
        String joined = names.stream().collect(Collectors.joining(", ", "[", "]"));
        System.out.println(joined); // [Alice, Bob, Cara]

        List<String> words = List.of("a", "bb", "ccc", "a");
        Map<String, Integer> lengths = words.stream()
            .collect(Collectors.toMap(
                word -> word,
                String::length,
                Math::max,
                LinkedHashMap::new
            ));
        System.out.println(lengths); // {a=1, bb=2, ccc=3}

        // Without a merge function, duplicate keys throw IllegalStateException:
        // Stream.of("a", "a").collect(Collectors.toMap(s -> s, s -> s));
    }
}
```

### C. `teeing`, `collectingAndThen`, and `mapMulti`
```java
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class AdvancedCollectorsDemo {
    public static void main(String[] args) {
        String summary = Stream.of(1, 2, 3, 4).collect(
            Collectors.teeing(
                Collectors.counting(),
                Collectors.summingInt(n -> n),
                (count, sum) -> count + ":" + sum
            )
        );
        System.out.println(summary); // 4:10

        List<Integer> unmodifiable = Stream.of(1, 2, 3).collect(
            Collectors.collectingAndThen(Collectors.toList(), List::copyOf)
        );
        System.out.println(unmodifiable); // [1, 2, 3]

        List<Integer> expanded = Stream.of(1, 2)
            .<Integer>mapMulti((value, consumer) -> {
                for (int i = 0; i < value; i++) {
                    consumer.accept(value);
                }
            })
            .toList();
        System.out.println(expanded); // [1, 2, 2]
    }
}
```

### D. Parallel Stream Basics and Traps
```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class ParallelStreamDemo {
    public static void main(String[] args) {
        List<Integer> safe = IntStream.rangeClosed(1, 5)
            .parallel()
            .boxed()
            .collect(Collectors.toList());
        System.out.println(safe.size()); // 5

        System.out.println(Stream.of(1, 2, 3).isParallel()); // false
        System.out.println(Stream.of(1, 2, 3).parallel().isParallel()); // true
        System.out.println(Stream.of(1, 2, 3).parallel().sequential().isParallel()); // false

        // UNSAFE: shared mutable ArrayList is not thread-safe.
        // List<Integer> unsafe = new ArrayList<>();
        // IntStream.range(0, 1000).parallel().forEach(unsafe::add);
        // Result size may be less than 1000 or exceptions may occur.

        // Duplicate keys without merge function:
        // Stream.of("a", "a").collect(Collectors.toMap(s -> s, s -> s));
        // RuntimeException: IllegalStateException

        // Null classifier result:
        // Stream.of("a").collect(Collectors.groupingBy(s -> null));
        // RuntimeException: NullPointerException
    }
}
```
