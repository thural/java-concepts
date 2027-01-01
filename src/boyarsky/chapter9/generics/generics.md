# Using Generics (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: Generic classes and methods, bounds, wildcards and PECS, type erasure, and compile-time traps.

---

## 1. Core Concepts & Exam Rules

### A. Generic Types and Methods
* **Generics** provide compile-time type safety and remove many explicit casts; the compiler inserts casts after type erasure.
* **Generic class/interface:** `class Box<T> { private T value; ... }`; `T` is a type parameter of the class.
* **Generic method:** type parameter declared before the return type:
  ```java
  static <T> T identity(T value) { return value; }
  ```
* **Diamond operator:** `Box<String> box = new Box<>();` infers the type argument from the target type.
* **Bounded type parameters:**
  * Upper bound: `<T extends Number>` allows `Number` methods on `T`.
  * Multiple bounds: `<T extends Number & Comparable<T>>`; a class bound, if present, must come first.
* **Generic inheritance:**
  * `class StringBox extends Box<String>` fixes the type argument.
  * `class GenericBox<T> extends Box<T>` passes the type parameter through.
  * `class Bad extends Box<T>` without declaring `T` on `Bad` → compile error.
* **Primitive type arguments are illegal:** `List<int>` does not compile; use `List<Integer>` and boxing/unboxing.

### B. Invariance, Wildcards, and PECS
* **Generics are invariant:** `List<Integer>` is **not** a subtype of `List<Number>`, even though `Integer` is a subtype of `Number`.
* **Unbounded wildcard `?`:** Represents an unknown type; `List<?>` is a supertype of every `List<T>`. Reading yields `Object`; adding non-null values is not allowed.
* **Upper-bounded wildcard `? extends T`:** Covariant read-only view.
  * Can read elements as `T`.
  * Cannot add elements (except `null`) because the concrete type may be a subtype of `T`.
* **Lower-bounded wildcard `? super T`:** Contravariant write-only-oriented view.
  * Can add `T` (or subtypes of `T`).
  * Reading yields `Object`, not `T`.
* **PECS:** **P**roducer **E**xtends, **C**onsumer **S**uper.
  * A source/producer uses `? extends T`.
  * A destination/consumer uses `? super T`.
* **Wildcard capture:** The compiler captures an unknown type; methods like `List<?>` can be manipulated by helper generic methods, e.g. `<T> void swap(List<T> list, int i, int j)`.
* **Wildcard restrictions:** A top-level wildcard cannot be used as a type argument to instantiate a class directly (`new ArrayList<?>()` is invalid); it is used in reference types and parameter/return types.

### C. Type Erasure and Restrictions
* **Erasure:** Generic type parameters are removed at runtime and replaced by their bounds (or `Object`). `List<Integer>` and `List<String>` both erase to raw `List`.
* **Runtime class token is the same:** `new ArrayList<Integer>().getClass() == new ArrayList<String>().getClass()` is `true`.
* **Cannot do with type parameters:**
  * `new T()` — no runtime constructor known.
  * `new T[5]` or `new List<String>[5]` — generic array creation is not allowed (unchecked workarounds exist).
  * `obj instanceof List<String>` — parameterized type is not reifiable; use `obj instanceof List<?>` or raw `List`.
  * `static T field;` — static members cannot reference class-level type parameters; static generic methods may declare their own `<T>`.
  * Overload solely by type argument: `void m(List<String>)` and `void m(List<Integer>)` have the same erasure and cannot coexist.
  * Primitive type parameters (`List<int>`).
* **Raw types:** `List list = new ArrayList();` compiles with unchecked warnings and disables generic checking. Mixing raw and parameterized types can lead to `ClassCastException` at runtime.
* **Unchecked casts:** `(List<String>) rawList` compiles with a warning; the runtime does not verify the element type until an element is retrieved and cast.
* **Arrays are covariant:** `Integer[]` is assignable to `Number[]`, but storing a `Double` in that `Number[]` throws `ArrayStoreException` at runtime. Generics avoid this with invariance.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Box<String> b = new Box<>(); b.set("x"); String s = b.get();` | **Valid output:** `x` | Generic type ensures `String` retrieval without cast. |
| `Box<String> b = new Box<>(); b.set(1);` | **Compiler Error** | `set` expects `String`, not `Integer`. |
| `List<Number> nums = new ArrayList<Integer>();` | **Compiler Error** | Generics are invariant; `List<Integer>` is not a `List<Number>`. |
| `Box<Object> b = new Box<String>();` | **Compiler Error** | Invariance; different type arguments are incompatible. |
| `List<? extends Number> nums = new ArrayList<Integer>();` | **Valid** | Upper-bounded wildcard accepts `List<Integer>`. |
| `nums.get(0);` on `List<? extends Number>` | **Valid output type:** `Number` | Reading yields the upper bound. |
| `nums.add(1);` on `List<? extends Number>` | **Compiler Error** | Concrete element type is unknown; cannot add non-null. |
| `List<? super Integer> nums = new ArrayList<Number>(); nums.add(1);` | **Valid** | Lower-bounded wildcard accepts `Integer` values. |
| `Integer i = nums.get(0);` on `List<? super Integer>` | **Compiler Error** | Reading yields `Object`, not `Integer`. |
| `Object o = nums.get(0);` | **Valid** | `Object` is the read type for `? super Integer`. |
| `List<?> list = List.of("a"); Object o = list.get(0);` | **Valid output:** `a` | Unbounded wildcard reads as `Object`. |
| `List<?> list = List.of("a"); list.add("b");` | **Compiler Error** | Cannot add non-null to `List<?>`; type is unknown. |
| `List<Object> list = new ArrayList<>(); list.add("s"); list.add(1);` | **Valid** | `List<Object>` accepts any object reference. |
| `List<int> list = new ArrayList<>();` | **Compiler Error** | Primitive type arguments are not allowed. |
| `class C<T> { static T value; }` | **Compiler Error** | Static member cannot use class-level type parameter. |
| `static <T> T identity(T value) { return value; }` | **Valid** | Static generic method declares its own type parameter. |
| `class C<T> { T create() { return new T(); } }` | **Compiler Error** | Cannot instantiate type parameter `T`. |
| `class C<T> { T[] values = new T[5]; }` | **Compiler Error** | Generic array creation is not allowed. |
| `if (obj instanceof List<String>) { }` | **Compiler Error** | Parameterized type is not reifiable. |
| `if (obj instanceof List<?>) { }` | **Valid** | Unbounded wildcard is reifiable. |
| `void m(List<String> l) {}` and `void m(List<Integer> l) {}` in one class | **Compiler Error** | Same erasure; duplicate method signature. |
| `List<String> l = (List<String>) rawList;` | **Compiles with unchecked warning** | Cast is not checked at runtime; may throw `ClassCastException` later. |
| `new ArrayList<Integer>().getClass() == new ArrayList<String>().getClass()` | **Valid output:** `true` | Type arguments are erased at runtime. |
| `Integer[] a = {1}; Number[] n = a; n[0] = 2.5;` | **Runtime Exception** | `ArrayStoreException` due to array covariance. |
| `class Bad extends Box<T> { }` | **Compiler Error** | `T` is not declared as a type parameter of `Bad`. |
| `class Good<T> extends Box<T> { }` | **Valid** | Type parameter forwarded to superclass. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Generic Class and Diamond Operator
```java
class Box<T> {
    private T value;

    Box(T value) {
        this.value = value;
    }

    T get() {
        return value;
    }

    void set(T value) {
        this.value = value;
    }
}

public class GenericBoxDemo {
    public static void main(String[] args) {
        Box<String> text = new Box<>("OCP");
        System.out.println(text.get()); // OCP

        Box<Integer> number = new Box<>(21);
        System.out.println(number.get() + 1); // 22
    }
}
```

### B. Generic Method with a Bound
```java
import java.util.List;

public class GenericMethodDemo {
    static <T extends Comparable<T>> T max(List<T> values) {
        T best = values.get(0);
        for (T value : values) {
            if (value.compareTo(best) > 0) {
                best = value;
            }
        }
        return best;
    }

    public static void main(String[] args) {
        System.out.println(max(List.of(3, 9, 4))); // 9
        System.out.println(max(List.of("beta", "alpha", "gamma"))); // gamma
    }
}
```

### C. PECS: Producer Extends, Consumer Super
```java
import java.util.ArrayList;
import java.util.List;

public class PecsDemo {
    static <T> void copy(List<? super T> destination, List<? extends T> source) {
        for (T value : source) {
            destination.add(value);
        }
    }

    public static void main(String[] args) {
        List<Integer> source = List.of(1, 2);
        List<Number> destination = new ArrayList<>();
        copy(destination, source);
        System.out.println(destination); // [1, 2]

        List<? extends Number> producer = source;
        Number first = producer.get(0);
        System.out.println(first); // 1

        List<? super Integer> consumer = new ArrayList<Number>();
        consumer.add(42);
        Object stored = consumer.get(0);
        System.out.println(stored); // 42
    }
}
```

### D. Edge Cases: Erasure, Raw Types, and Compiler Traps
```java
import java.util.ArrayList;
import java.util.List;

public class GenericsTraps {
    // DOES NOT COMPILE: static member cannot use class type parameter
    // static class Holder<T> { static T value; }

    // DOES NOT COMPILE: parameterized types have the same erasure
    // static void process(List<String> values) { }
    // static void process(List<Integer> values) { }

    static <T> T identity(T value) {
        return value;
    }

    public static void main(String[] args) {
        // DOES NOT COMPILE: invariant assignment
        // List<Number> numbers = new ArrayList<Integer>();

        // DOES NOT COMPILE: can't add to upper-bounded wildcard
        // List<? extends Number> producer = List.of(1, 2);
        // producer.add(3);

        // DOES NOT COMPILE: can't instantiate T or create T[]
        // T t = new T();
        // T[] array = new T[3];

        // DOES NOT COMPILE: parameterized instanceof
        // Object obj = List.of("a");
        // if (obj instanceof List<String>) { }

        @SuppressWarnings("unchecked")
        List<String> raw = (List<String>) (List<?>) new ArrayList<Integer>();
        // raw.add("unsafe"); // Compiles, but later retrieval can throw ClassCastException
        System.out.println(raw.getClass()); // class java.util.ArrayList

        System.out.println(identity("generic")); // generic

        Object obj = List.of("a");
        System.out.println(obj instanceof List<?>); // true
    }
}
```
