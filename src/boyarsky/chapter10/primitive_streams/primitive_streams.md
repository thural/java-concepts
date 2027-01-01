# Working with Primitive Streams (OCP Java SE 21 | 1Z0-830)

**Chapter 10: Streams** | Scope: `IntStream`, `LongStream`, `DoubleStream`, primitive stream creation, calculations, statistics, boxing, and traps.

---

## 1. Core Concepts & Exam Rules

### A. Primitive Stream Types and Creation
* Java provides three primitive stream interfaces: `IntStream`, `LongStream`, and `DoubleStream`.
* There are **no** `BooleanStream`, `CharStream`, `ShortStream`, `ByteStream`, or `FloatStream` types; use `Stream<T>` or widening to `IntStream`/`DoubleStream` as appropriate.
* **Common creation methods:**
  * `IntStream.of(1, 2, 3)` / `LongStream.of(...)` / `DoubleStream.of(...)`
  * `IntStream.range(start, endExclusive)` — excludes `end`.
  * `IntStream.rangeClosed(start, endInclusive)` — includes `end`.
  * `Arrays.stream(int[])` / `Arrays.stream(long[])` / `Arrays.stream(double[])`
  * `IntStream.iterate(seed, next)` and `IntStream.generate(supplier)` (infinite).
  * `Stream<Integer>.mapToInt(...)`, `Stream<Long>.mapToLong(...)`, `Stream<Double>.mapToDouble(...)`.
  * `Stream<T>.mapToInt(ToIntFunction)` / `mapToLong` / `mapToDouble`.
* **Range edge cases:**
  * `IntStream.range(5, 5)` is empty.
  * `IntStream.range(5, 1)` is empty.
  * `IntStream.rangeClosed(5, 5)` contains one element: `5`.
  * `IntStream.rangeClosed(5, 1)` is empty.
* **Object conversion:** `boxed()` converts `IntStream` to `Stream<Integer>`, `LongStream` to `Stream<Long>`, and `DoubleStream` to `Stream<Double>`.
* `mapToObj(...)` converts each primitive element to an object; `mapToInt`/`mapToLong`/`mapToDouble` convert between stream kinds.

### B. Intermediate and Terminal Operations
* Primitive streams support the same lazy intermediate operations as object streams: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `peek`, `limit`, `skip`, `takeWhile`, `dropWhile`.
* Additional conversions include `mapToObj`, `mapToLong`, `mapToDouble`, `asLongStream`, `asDoubleStream`, and `boxed`.
* **Primitive terminal operations and return types:**
  * `sum()` — returns primitive `int`/`long`/`double`; empty stream returns `0`.
  * `average()` — returns `OptionalDouble`; empty stream returns empty optional.
  * `min()` / `max()` — return `OptionalInt`, `OptionalLong`, or `OptionalDouble`; empty stream returns empty optional.
  * `summaryStatistics()` — returns `IntSummaryStatistics`, `LongSummaryStatistics`, or `DoubleSummaryStatistics`.
  * `toArray()` — returns a primitive array (`int[]`, `long[]`, `double[]`).
  * `count()` — returns `long`.
  * `reduce(...)` — primitive reductions.
  * `findFirst()` / `findAny()` — return primitive optional (`OptionalInt`, etc.).
  * `anyMatch` / `allMatch` / `noneMatch` — return `boolean`.
  * `forEach` — consumes each primitive.
* **Collectors:** Primitive streams do not directly accept standard `Collectors.toList()`; call `boxed()` first, or use `mapToObj`/`collect` for primitive-specific collection. Example: `IntStream.range(1, 4).boxed().collect(Collectors.toList())`.
* **Statistics object:** `summaryStatistics()` collects count, sum, minimum, average, and maximum in one pass. It is mutable via `accept`/`combine` and exposes getters such as `getCount()`, `getSum()`, `getMin()`, `getMax()`, and `getAverage()`.
* **Empty statistics sentinel values:** For `IntSummaryStatistics`, an empty statistics object reports `getMin()` as `Integer.MAX_VALUE`, `getMax()` as `Integer.MIN_VALUE`, and `getAverage()` as `0.0`. Prefer `min()`/`max()`/`average()` when emptiness must be distinguished.
* **Overflow:** `IntStream.sum()` returns an `int` and can overflow silently; use `LongStream` or convert with `mapToLong(...).sum()` when the total may exceed `int` range.

### C. Boxing, Unboxing, and Type Restrictions
* `IntStream` is **not** a `Stream<Integer>`; assignment from one to the other requires a conversion method such as `boxed()` or `mapToObj`.
* `boxed()` creates wrapper objects and can be less efficient than primitive operations.
* Converting `Stream<Integer>` to `IntStream` unboxes elements; a `null` element causes `NullPointerException` when processed.
* Primitive stream `map` functions use primitive functional interfaces (`IntUnaryOperator`, `IntPredicate`, etc.), avoiding boxing.
* `OptionalInt`/`OptionalLong`/`OptionalDouble` are returned by `min`, `max`, `findFirst`, and `findAny`; use `getAsInt`/`getAsLong`/`getAsDouble`, `orElse`, and `isPresent`, and expect `NoSuchElementException` when calling a getter on an empty primitive optional.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `IntStream.range(1, 5).count()` | **Valid output:** `4` | End is exclusive: `1, 2, 3, 4`. |
| `IntStream.rangeClosed(1, 5).count()` | **Valid output:** `5` | End is inclusive. |
| `IntStream.range(5, 1).count()` | **Valid output:** `0` | Empty range when start is greater than end. |
| `IntStream.rangeClosed(5, 5).count()` | **Valid output:** `1` | Single inclusive endpoint. |
| `IntStream.range(1, 5).sum()` | **Valid output:** `10` | Sum of `1 + 2 + 3 + 4`. |
| `IntStream.range(1, 5).average().getAsDouble()` | **Valid output:** `2.5` | `10 / 4`. |
| `IntStream.empty().sum()` | **Valid output:** `0` | Empty primitive sum is zero. |
| `IntStream.empty().average()` | **Valid:** empty `OptionalDouble` | `isPresent()` is `false`. |
| `IntStream.empty().min().getAsInt()` | **Runtime Exception** | `NoSuchElementException`; empty `OptionalInt`. |
| `IntStream.rangeClosed(1, 3).summaryStatistics().getAverage()` | **Valid output:** `2.0` | Average of `1, 2, 3`. |
| `IntStream.empty().summaryStatistics().getAverage()` | **Valid output:** `0.0` | Statistics empty average sentinel. |
| `IntStream.empty().summaryStatistics().getMin()` | **Valid output:** `2147483647` | `Integer.MAX_VALUE` sentinel. |
| `IntStream.range(1, 4).toArray()` | **Valid:** `int[] {1, 2, 3}` | Primitive array return type. |
| `IntStream.range(1, 4).boxed().toList()` | **Valid output:** `[1, 2, 3]` | `boxed()` converts to `Stream<Integer>`. |
| `Stream<Integer> s = IntStream.range(1, 3);` | **Compiler Error** | `IntStream` is not a `Stream<Integer>`. |
| `Stream.of(1, null).mapToInt(Integer::intValue).sum()` | **Runtime Exception** | `NullPointerException` while unboxing `null`. |
| `Stream.of("a", "bb").mapToInt(String::length).sum()` | **Valid output:** `3` | `mapToInt` on object stream. |
| `IntStream.rangeClosed(1, 3).mapToObj(i -> "n" + i).toList()` | **Valid output:** `[n1, n2, n3]` | Converts primitive stream to object stream. |
| `IntStream.of(1, 2).flatMap(n -> IntStream.of(n, n)).toArray()` | **Valid array:** `[1, 1, 2, 2]` | Primitive `flatMap` returns `IntStream`. |
| `DoubleStream.of(1.0, 2.5).sum()` | **Valid output:** `3.5` | Double primitive stream. |
| `IntStream.of(Integer.MAX_VALUE, 1).sum()` | **Valid output:** `-2147483648` | Silent `int` overflow; no exception. |
| `IntStream.range(1, 4).limit(-1)` | **Runtime Exception** | `IllegalArgumentException`. |
| `IntStream.range(1, 4).boxed().collect(Collectors.toList())` | **Valid output:** `[1, 2, 3]` | Boxing allows standard collectors. |
| `IntStream.range(1, 4).collect(Collectors.toList())` | **Compiler Error** | Primitive stream does not match generic object `Collector` type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Ranges, Sums, Averages, and Statistics
```java
import java.util.IntSummaryStatistics;
import java.util.OptionalDouble;
import java.util.stream.IntStream;

public class PrimitiveStatsDemo {
    public static void main(String[] args) {
        System.out.println(IntStream.range(1, 5).count()); // 4
        System.out.println(IntStream.rangeClosed(1, 5).count()); // 5
        System.out.println(IntStream.range(1, 5).sum()); // 10

        OptionalDouble average = IntStream.range(1, 5).average();
        System.out.println(average.getAsDouble()); // 2.5

        IntSummaryStatistics stats = IntStream.rangeClosed(1, 4).summaryStatistics();
        System.out.println(stats.getCount());   // 4
        System.out.println(stats.getSum());     // 10
        System.out.println(stats.getMin());     // 1
        System.out.println(stats.getMax());     // 4
        System.out.println(stats.getAverage()); // 2.5
    }
}
```

### B. `mapToObj`, `boxed`, and `flatMap`
```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class PrimitiveConversionDemo {
    public static void main(String[] args) {
        int[] array = IntStream.rangeClosed(1, 3).toArray();
        System.out.println(Arrays.toString(array)); // [1, 2, 3]

        List<Integer> boxed = IntStream.rangeClosed(1, 3).boxed().toList();
        System.out.println(boxed); // [1, 2, 3]

        List<String> labels = IntStream.rangeClosed(1, 3)
            .mapToObj(n -> "n" + n)
            .toList();
        System.out.println(labels); // [n1, n2, n3]

        int totalLength = Stream.of("a", "bb", "ccc")
            .mapToInt(String::length)
            .sum();
        System.out.println(totalLength); // 6

        int[] flat = IntStream.of(1, 2)
            .flatMap(n -> IntStream.of(n, n))
            .toArray();
        System.out.println(Arrays.toString(flat)); // [1, 1, 2, 2]
    }
}
```

### C. Empty Streams and Optional Returns
```java
import java.util.OptionalDouble;
import java.util.OptionalInt;
import java.util.stream.IntStream;

public class PrimitiveEmptyDemo {
    public static void main(String[] args) {
        System.out.println(IntStream.empty().sum()); // 0

        OptionalDouble average = IntStream.empty().average();
        System.out.println(average.isPresent()); // false

        OptionalInt min = IntStream.empty().min();
        System.out.println(min.isEmpty()); // true
        System.out.println(min.orElse(-1)); // -1

        System.out.println(IntStream.empty().summaryStatistics().getAverage()); // 0.0
        System.out.println(IntStream.empty().summaryStatistics().getMin()); // 2147483647
    }
}
```

### D. Edge Cases and Compiler/Runtime Traps
```java
import java.util.List;
import java.util.stream.IntStream;
import java.util.stream.Stream;

public class PrimitiveStreamTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: IntStream is not Stream<Integer>
        // Stream<Integer> invalid = IntStream.range(1, 3);

        // Valid boxing conversion
        Stream<Integer> valid = IntStream.range(1, 3).boxed();
        System.out.println(valid.toList()); // [1, 2]

        // Runtime NullPointerException when unboxing a null stream element
        // Stream.of(1, null).mapToInt(Integer::intValue).sum();

        // Empty optional getters throw NoSuchElementException
        // IntStream.empty().min().getAsInt();

        // Negative limit/skip throw IllegalArgumentException
        // IntStream.range(1, 4).limit(-1);

        // Silent int overflow
        System.out.println(IntStream.of(Integer.MAX_VALUE, 1).sum()); // -2147483648

        // Infinite primitive stream requires limit/short-circuit
        System.out.println(IntStream.iterate(1, n -> n + 1).limit(3).toList()); // [1, 2, 3]

        // Empty range
        System.out.println(IntStream.range(5, 1).count()); // 0
    }
}
```
