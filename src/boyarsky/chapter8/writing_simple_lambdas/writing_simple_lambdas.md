# Writing Simple Lambdas (OCP Java SE 21 | 1Z0-830)

**Chapter 8: Lambdas and Functional Interfaces** | Scope: Lambda syntax, target typing, functional interface assignment, block lambdas, and lambda vs. anonymous class rules.

---

## 1. Core Concepts & Exam Rules

### A. Lambda Syntax
* A lambda is a concise implementation of a **functional interface** (an interface with exactly one abstract method).
* **Basic forms:**
  * `() -> System.out.println("run");` — no parameters.
  * `x -> x * 2` — one inferred parameter (parentheses optional only for a single inferred parameter).
  * `(x, y) -> x + y` — multiple parameters require parentheses.
  * `(String s) -> s.length()` — explicit parameter types require parentheses.
  * Block body: `(x) -> { int y = x + 1; return y; }` — must use `return` if a value is expected; all paths must return.
* A lambda with a single expression body has an implicit return value; no semicolon after the expression inside the lambda.
* Lambdas do **not** have a declared name or modifier list.

### B. Target Typing and Assignment
* A lambda has no standalone type; it must be assigned to a compatible **functional interface** target (variable, parameter, return value, cast, or method argument).
* **`var` trap:** `var task = () -> {};` → **Compiler Error**; `var` cannot infer a lambda target type.
* The lambda parameter types may be inferred from the target interface or declared explicitly.
* Parameter names cannot conflict with local variables in the enclosing scope (see `variables_in_lambdas`).
* **Overload ambiguity:** Passing a lambda to overloaded methods may become ambiguous if both overloads accept different functional interfaces with compatible signatures.

### C. Lambda vs. Anonymous Class
| Feature | Lambda | Anonymous class |
| :--- | :--- | :--- |
| Purpose | Implement a functional interface | Implement interface or extend a class |
| `this` | Refers to the **enclosing instance** | Refers to the anonymous object |
| `super` | Enclosing `super` (if available) | Anonymous superclass instance |
| Constructors | None | Cannot declare constructors; instance initializer blocks allowed |
| Instance fields | None declared directly | Allowed |
| Stateful instances | Compile-time implementation; may reuse/differ, avoid relying on identity | Distinct object per `new` |
| Method overrides | Only the single abstract method | Any applicable methods |

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Runnable r = () -> System.out.println("go");` | **Valid** | Lambda matches `run()` with no args/void return. |
| `Function<Integer, Integer> f = x -> x * 2;` | **Valid** | Parameter/return inferred from `Function`. |
| `Function<Integer, Integer> f = x -> { return x * 2; };` | **Valid** | Block body with `return`. |
| `Function<Integer, Integer> f = x -> { x * 2; };` | **Compiler Error** | Block lambda must return a value. |
| `Runnable r = x -> System.out.println(x);` | **Compiler Error** | `Runnable.run()` takes no parameters. |
| `Supplier<Integer> s = () -> "text";` | **Compiler Error** | Lambda returns `String`, incompatible with `Integer`. |
| `Object o = () -> {};` | **Compiler Error** | `Object` is not a functional interface target. |
| `var r = () -> {};` | **Compiler Error** | `var` cannot infer type from lambda without target type. |
| `Runnable r = (a, b) -> {};` | **Compiler Error** | `run()` has zero parameters. |
| `Consumer<String> c = (String s) -> System.out.println(s);` | **Valid** | Explicit parameter type matches target. |
| `Consumer<String> c = (int x) -> {};` | **Compiler Error** | Parameter type `int` incompatible with `Consumer<String>`'s `String`. |
| Lambda body throws unchecked exception | **Valid if signature allows**; runtime exception if thrown | Functional interface method throws clause matters for checked exceptions. |
| Lambda assigned to non-functional interface (2 abstract methods) | **Compiler Error** | Target interface is not functional. |
| `Runnable r = () -> { return 1; };` | **Compiler Error** | `Runnable.run()` is `void`; cannot return a value. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Supplier;

public class SimpleLambdaDemo {
    public static void main(String[] args) {
        Runnable noArgs = () -> System.out.println("running");
        noArgs.run(); // running

        Function<Integer, Integer> square = x -> x * x;
        System.out.println(square.apply(5)); // 25

        Supplier<String> supplier = () -> "supplied";
        System.out.println(supplier.get()); // supplied

        Consumer<String> printer = message -> {
            System.out.println("Msg: " + message);
        };
        printer.accept("OCP"); // Msg: OCP
    }
}
```

### B. Block Lambda and Explicit Types
```java
import java.util.function.BiFunction;

public class BlockLambdaDemo {
    public static void main(String[] args) {
        BiFunction<Integer, Integer, Integer> sum = (Integer a, Integer b) -> {
            int result = a + b;
            return result;
        };
        System.out.println(sum.apply(3, 4)); // 7
    }
}
```

### C. Edge Cases and Traps
```java
public class LambdaTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: Object is not a functional interface
        // Object o = () -> {};

        // DOES NOT COMPILE: cannot infer lambda type with var
        // var r = () -> {};

        // DOES NOT COMPILE: wrong parameter count
        // Runnable bad = (a) -> {};

        // DOES NOT COMPILE: block lambda missing return
        // Function<Integer, Integer> f = x -> { x + 1; };

        Runnable valid = () -> { return; }; // valid for void
        valid.run();
        System.out.println("done");
    }
}
```
