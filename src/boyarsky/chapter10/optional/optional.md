# Using Optional (OCP Java SE 21 | 1Z0-830)

**Chapter 10: Streams** | Scope: `Optional` creation, safe access, fallback evaluation, transformation methods, primitive optionals, and traps.

---

## 1. Core Concepts & Exam Rules

### A. `Optional` Fundamentals
* `Optional<T>` is a container that may contain a single **non-null** value or be empty.
* It is immutable and primarily intended as a return type to represent "no result" without returning `null`.
* **Creation:**
  * `Optional.empty()` — empty optional.
  * `Optional.of(value)` — wraps a non-null value; passing `null` throws `NullPointerException`.
  * `Optional.ofNullable(value)` — wraps the value if non-null; returns empty if the value is `null`.
* **Primitive variants:** `OptionalInt`, `OptionalLong`, and `OptionalDouble` avoid boxing. There is no `OptionalBoolean`, `OptionalByte`, or other primitive optional type.
* `Optional` is **not** a functional interface and is not a `Stream`; use `optional.stream()` to obtain a stream view.
* An `Optional` never contains `null`; operations that would produce `null` generally produce an empty `Optional` (or throw, depending on the method).

### B. Presence Checks and Access
| Method | Behavior |
| :--- | :--- |
| `isPresent()` | Returns `true` if a value is present. |
| `isEmpty()` | Returns `true` if empty (Java 11). |
| `get()` | Returns the value or throws `NoSuchElementException` when empty. |
| `ifPresent(Consumer)` | Runs consumer only when present. |
| `ifPresentOrElse(Consumer, Runnable)` | Runs consumer when present; otherwise runs runnable (Java 9). |
| `orElse(T other)` | Returns value or `other`; `other` is evaluated eagerly. |
| `orElseGet(Supplier<? extends T>)` | Returns value or supplier result; supplier is lazy and invoked only when empty. |
| `orElseThrow()` | Returns value or throws `NoSuchElementException` (Java 10). |
| `orElseThrow(Supplier<? extends X>)` | Returns value or throws supplier-created exception; supplier invoked only when empty. |
| `or(Supplier<? extends Optional<? extends T>>)` | Returns this optional if present; otherwise returns supplied optional (Java 9). |

* **Primitive optional access:** `OptionalInt`/`OptionalLong`/`OptionalDouble` use `getAsInt`, `getAsLong`, and `getAsDouble`, plus `orElse`, `orElseGet`, `orElseThrow`, `isPresent`, `isEmpty`, and related methods.
* **Calling `get()` on empty:** Compiles fine; throws `NoSuchElementException` at runtime.
* **`orElse` vs. `orElseGet`:** `orElse(expensiveFallback())` evaluates `expensiveFallback()` even when the optional is present. `orElseGet(() -> expensiveFallback())` evaluates the supplier only when empty.

### C. Transforming Optional Values
| Method | Behavior |
| :--- | :--- |
| `filter(Predicate<? super T>)` | Returns the same optional if present and matching; otherwise empty. |
| `map(Function<? super T, ? extends U>)` | Transforms value and wraps result in `Optional`; mapper returning `null` yields empty. |
| `flatMap(Function<? super T, ? extends Optional<? extends U>>)` | Transforms to another optional without nested `Optional<Optional<U>>`. |
| `stream()` | Returns a stream containing zero elements when empty or one element when present (Java 9). |
| `equals` / `hashCode` | Based on presence and contained value; two present optionals are equal if their values are equal. |

* **`map` is null-safe for the mapper result:** `Optional.of("x").map(s -> null)` returns `Optional.empty()`.
* **`flatMap` requires an `Optional` return:** `Optional.of("x").flatMap(s -> s.length())` does not compile; use `s -> Optional.of(s.length())`.
* **`flatMap` and `null`:** Returning `null` from the `flatMap` mapper throws `NullPointerException` when the optional is present.
* **Empty short-circuits transformations:** On an empty optional, `map`, `filter`, and `flatMap` return empty without invoking the function/predicate.
* **`Optional` is not for arithmetic:** Primitive optionals (`OptionalInt`, etc.) are more appropriate than `Optional<Integer>` when boxing overhead or primitive return methods are needed.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Optional.of(null)` | **Runtime Exception** | `NullPointerException`; use `ofNullable`. |
| `Optional.ofNullable(null)` | **Valid:** empty optional | `isPresent()` is `false`, `isEmpty()` is `true`. |
| `Optional.empty().get()` | **Runtime Exception** | `NoSuchElementException`. |
| `Optional.empty().orElse("fallback")` | **Valid output:** `fallback` | Empty optional returns fallback. |
| `Optional.of("x").orElse(fallback())` | **Valid; `fallback()` still evaluated** | `orElse` argument is evaluated eagerly before the method call. |
| `Optional.of("x").orElseGet(() -> fallback())` | **Valid; `fallback()` not invoked** | Lazy supplier called only when empty. |
| `Optional.empty().orElseThrow()` | **Runtime Exception** | `NoSuchElementException`. |
| `Optional.empty().orElseThrow(IllegalStateException::new)` | **Runtime Exception** | Supplied `IllegalStateException` is thrown only when empty. |
| `Optional.of("x").map(String::length).get()` | **Valid output:** `1` | Mapper result is wrapped in `Optional<Integer>`. |
| `Optional.of("x").map(s -> null)` | **Valid:** empty optional | `map` uses `ofNullable` on the mapper result. |
| `Optional.of("x").flatMap(s -> null)` | **Runtime Exception** | `NullPointerException`; `flatMap` requires a non-null `Optional` result. |
| `Optional.of("x").flatMap(s -> s.length())` | **Compiler Error** | `flatMap` mapper must return an `Optional`, not a raw value. |
| `Optional.of(3).filter(n -> n > 5)` | **Valid:** empty optional | Predicate fails; original optional not modified. |
| `Optional.empty().or(() -> Optional.of(9)).get()` | **Valid output:** `9` | Supplier provides optional when receiver is empty. |
| `Optional.of("x").or(() -> Optional.of("y")).get()` | **Valid output:** `x` | Existing optional is returned; supplier not used. |
| `Optional.of("x").stream().count()` | **Valid output:** `1` | Present optional stream has one element. |
| `Optional.empty().stream().count()` | **Valid output:** `0` | Empty optional stream has no elements. |
| `OptionalInt.of(5).getAsInt()` | **Valid output:** `5` | Primitive optional accessor. |
| `OptionalInt.empty().getAsInt()` | **Runtime Exception** | `NoSuchElementException`. |
| `OptionalInt.empty().orElse(-1)` | **Valid output:** `-1` | Primitive optional fallback. |
| `Optional.of("x").equals(Optional.of("x"))` | **Valid output:** `true` | Equality compares contained values. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creation and Safe Access
```java
import java.util.Optional;

public class OptionalBasicsDemo {
    public static void main(String[] args) {
        Optional<String> present = Optional.of("OCP");
        Optional<String> empty = Optional.ofNullable(null);

        System.out.println(present.isPresent()); // true
        System.out.println(empty.isEmpty());     // true
        System.out.println(present.get());       // OCP
        System.out.println(empty.orElse("fallback")); // fallback

        if (present.isPresent()) {
            System.out.println("Value: " + present.get()); // Value: OCP
        }
    }
}
```

### B. `map`, `flatMap`, and `filter`
```java
import java.util.Optional;

public class OptionalTransformDemo {
    public static void main(String[] args) {
        Optional<String> text = Optional.of("  Java 21  ");

        Optional<Integer> length = text.map(String::trim).map(String::length);
        System.out.println(length.orElse(-1)); // 7

        Optional<String> upper = Optional.of("ocp")
            .flatMap(value -> Optional.of(value.toUpperCase()));
        System.out.println(upper.get()); // OCP

        Optional<Integer> filtered = Optional.of(3).filter(n -> n > 5);
        System.out.println(filtered.isPresent()); // false

        System.out.println(Optional.of("x").map(s -> null).isEmpty()); // true

        // Optional.of("x").flatMap(s -> s.length()); // DOES NOT COMPILE
        // Optional.of("x").flatMap(s -> null); // RuntimeException: NullPointerException
    }
}
```

### C. Eager `orElse` vs. Lazy `orElseGet`
```java
import java.util.Optional;

public class OptionalFallbackDemo {
    static String fallback() {
        System.out.println("fallback evaluated");
        return "fallback";
    }

    public static void main(String[] args) {
        Optional<String> present = Optional.of("OCP");
        Optional<String> empty = Optional.empty();

        System.out.println(present.orElse(fallback()));
        // Output:
        // fallback evaluated
        // OCP

        System.out.println(present.orElseGet(() -> fallback()));
        // Output:
        // OCP

        System.out.println(empty.orElseGet(() -> fallback()));
        // Output:
        // fallback evaluated
        // fallback
    }
}
```

### D. `or`, `stream`, and Primitive Optionals
```java
import java.util.Optional;
import java.util.OptionalInt;

public class OptionalEdgesDemo {
    public static void main(String[] args) {
        Optional<String> recovered = Optional.<String>empty()
            .or(() -> Optional.of("recovered"));
        System.out.println(recovered.get()); // recovered

        System.out.println(Optional.of("x").or(() -> Optional.of("y")).get()); // x
        System.out.println(Optional.empty().stream().count()); // 0
        System.out.println(Optional.of("x").stream().count()); // 1

        OptionalInt number = OptionalInt.of(21);
        System.out.println(number.getAsInt()); // 21
        System.out.println(OptionalInt.empty().orElse(-1)); // -1

        Optional.of("x").ifPresentOrElse(
            value -> System.out.println("present: " + value), // present: x
            () -> System.out.println("missing")
        );

        // Optional.empty().orElseThrow(); // NoSuchElementException
        // OptionalInt.empty().getAsInt(); // NoSuchElementException
    }
}
```
