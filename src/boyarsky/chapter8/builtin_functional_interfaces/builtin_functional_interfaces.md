# Working with Built-in Functional Interfaces (OCP Java SE 21 | 1Z0-830)

**Chapter 8: Lambdas and Functional Interfaces** | Scope: `java.util.function` core interfaces, primitive specializations, default composition methods, and common traps.

---

## 1. Core Concepts & Exam Rules

### A. Core Functional Interfaces (`java.util.function`)
| Interface | Abstract Method | Input | Return |
| :--- | :--- | :--- | :--- |
| `Supplier<T>` | `get()` | none | `T` |
| `Consumer<T>` | `accept(T t)` | one `T` | `void` |
| `BiConsumer<T,U>` | `accept(T t, U u)` | two | `void` |
| `Predicate<T>` | `test(T t)` | one `T` | `boolean` |
| `BiPredicate<T,U>` | `test(T t, U u)` | two | `boolean` |
| `Function<T,R>` | `apply(T t)` | one `T` | `R` |
| `BiFunction<T,U,R>` | `apply(T t, U u)` | two | `R` |
| `UnaryOperator<T>` | `apply(T t)` | one `T` | `T` (extends `Function<T,T>`) |
| `BinaryOperator<T>` | `apply(T t, T u)` | two `T` | `T` (extends `BiFunction<T,T,T>`) |

* **Primitive specializations:** `IntSupplier`, `IntConsumer`, `IntPredicate`, `IntFunction<R>`, `IntUnaryOperator`, `IntBinaryOperator`, `Long...`, `Double...`, `BooleanSupplier`, `ToIntFunction<T>`, `IntToDoubleFunction`, etc. Used to avoid boxing overhead.
* **`Runnable` / `Callable`:** Also functional interfaces (`run()` void; `call()` returns value and throws `Exception`).
* **`Comparator<T>`:** Functional interface (`compare(T,T)` abstract) though not in `java.util.function`.

### B. Default Composition Methods
* **`Predicate`:** `and(other)`, `or(other)`, `negate()`, `isEqual(obj)`, `not(pred)` (Java 11).
* **`Function`:** `andThen(after)`, `compose(before)`, `identity()`.
* **`Consumer`:** `andThen(after)`.
* **`UnaryOperator`:** `identity()`.
* **`BinaryOperator`:** `minBy(comparator)`, `maxBy(comparator)`.
* **BiFunction** has `andThen(after)`.
* Composition order matters: `f.andThen(g)` applies `f` first then `g`; `f.compose(g)` applies `g` first then `f`.

### C. Primitive Specialization Naming Rules
* **`IntFunction<R>`:** takes `int`, returns `R`.
* **`ToIntFunction<T>`:** takes `T`, returns `int`.
* **`IntToLongFunction`:** takes `int`, returns `long`.
* **`ObjIntConsumer<T>`:** takes object + `int`, returns `void`.
* **Boolean specializations:** `BooleanSupplier` exists; no `BooleanConsumer`/`BooleanFunction` generic; use `Consumer<Boolean>`/`Function<Boolean,R>` if needed.
* **No primitive `BiFunction` for mixed primitive combinations:** use explicit parameter types or boxed interfaces.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Supplier<String> s = () -> "hi";` | **Valid output:** `hi` | `get()` takes no args. |
| `Consumer<String> c = s -> System.out.println(s);` | **Valid** | `accept` takes one arg, void return. |
| `Predicate<String> p = s -> s.isEmpty();` | **Valid output:** `true` for `""` | `test` returns boolean. |
| `Function<Integer, Integer> f = x -> x + 1;` | **Valid output:** `6` for `5` | `apply`. |
| `UnaryOperator<String> u = s -> s.toUpperCase();` | **Valid** | Input/output both `String`. |
| `BinaryOperator<Integer> add = (a, b) -> a + b;` | **Valid output:** `9` | Inputs/output both `Integer`. |
| `Predicate<String> empty = String::isEmpty;` | **Valid** | Method reference matches `test(String)`. |
| `Function<String, Boolean> f = String::isEmpty;` | **Valid** | `boolean` boxes to `Boolean` in `R`. |
| `IntPredicate p = x -> x > 0;` | **Valid** | Primitive int param, boolean return. |
| `Function<String, Integer> f = Integer::parseInt;` | **Valid** | Static method reference. |
| `BiFunction<Integer, Integer, Integer> b = (a, a) -> a + a;` | **Compiler Error** | Lambda parameter names must be distinct. |
| `Predicate<String> p = s -> s.isEmpty(); p.negate().test("x")` | **Valid output:** `false` | `negate()` inverts predicate. |
| `Function<Integer,Integer> f = x -> x + 1; f.andThen(x -> x * 2).apply(3)` | **Valid output:** `8` | `(3+1)*2`. |
| `Function<Integer,Integer> f = x -> x + 1; f.compose(x -> x * 2).apply(3)` | **Valid output:** `7` | `(3*2)+1`. |
| `Supplier<?> s = () -> "ok";` | **Valid** | Wildcard generic target. |
| `Consumer<String> c = x -> { return x; };` | **Compiler Error** | `Consumer` is void; value return not allowed. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.function.BiFunction;
import java.util.function.BinaryOperator;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.function.Supplier;
import java.util.function.UnaryOperator;

public class BuiltinFunctionalDemo {
    public static void main(String[] args) {
        Supplier<String> supplier = () -> "hello";
        Consumer<String> consumer = s -> System.out.println(s);
        Predicate<String> isEmpty = s -> s.isEmpty();
        Function<Integer, Integer> inc = x -> x + 1;
        BiFunction<Integer, Integer, Integer> sum = (a, b) -> a + b;
        UnaryOperator<String> upper = s -> s.toUpperCase();
        BinaryOperator<Integer> max = BinaryOperator.maxBy(Integer::compareTo);

        consumer.accept(supplier.get());          // hello
        System.out.println(isEmpty.test(""));     // true
        System.out.println(inc.apply(4));         // 5
        System.out.println(sum.apply(2, 3));      // 5
        System.out.println(upper.apply("ocp"));   // OCP
        System.out.println(max.apply(4, 9));      // 9
    }
}
```

### B. Composition Methods
```java
import java.util.function.Function;
import java.util.function.Predicate;

public class CompositionDemo {
    public static void main(String[] args) {
        Function<Integer, Integer> addOne = x -> x + 1;
        Function<Integer, Integer> timesTwo = x -> x * 2;

        System.out.println(addOne.andThen(timesTwo).apply(3)); // 8
        System.out.println(addOne.compose(timesTwo).apply(3)); // 7

        Predicate<Integer> isEven = x -> x % 2 == 0;
        Predicate<Integer> isPositive = x -> x > 0;
        System.out.println(isEven.and(isPositive).test(4)); // true
        System.out.println(isEven.or(isPositive).test(-3)); // false
        System.out.println(isEven.negate().test(4));        // false
    }
}
```

### C. Primitive Specializations and Traps
```java
import java.util.function.IntFunction;
import java.util.function.IntPredicate;
import java.util.function.IntUnaryOperator;
import java.util.function.ToIntFunction;

public class PrimitiveFunctionalDemo {
    public static void main(String[] args) {
        IntPredicate positive = x -> x > 0;
        IntUnaryOperator doubled = x -> x * 2;
        ToIntFunction<String> length = String::length;
        IntFunction<String> repeat = n -> "x".repeat(n);

        System.out.println(positive.test(5));         // true
        System.out.println(doubled.applyAsInt(7));    // 14
        System.out.println(length.applyAsInt("abc")); // 3
        System.out.println(repeat.apply(3));          // xxx
    }
}
```
