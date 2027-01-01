# Working with Variables in Lambdas (OCP Java SE 21 | 1Z0-830)

**Chapter 8: Lambdas and Functional Interfaces** | Scope: Effectively final capture, variable shadowing rules, `this` semantics, and lambda-side state access.

---

## 1. Core Concepts & Exam Rules

### A. Effectively Final Local Variables
* A lambda can capture a local variable from its enclosing scope only if that variable is **effectively final** (or explicitly `final`).
* **Effectively final:** assigned exactly once (declared with an initializer or assigned once before use) and never reassigned afterward.
* A captured local variable's value cannot be changed inside the lambda; attempting reassignment → **Compiler Error**.
* Reassigning the local variable in the enclosing method after creating the lambda also breaks effectively-final status → **Compiler Error** at the lambda capture.
* `final` is not required explicitly, but the variable must behave as final.

### B. Shadowing Rules
* Lambda parameters and local variables declared inside the lambda **cannot reuse** the name of a local variable in the enclosing method (unlike some other languages).
  * `int x = 1; Consumer<Integer> c = x -> {};` → **Compiler Error**.
* Lambda parameters/local variables **may** shadow **instance/static fields** of the enclosing class.
* A lambda cannot declare a local variable with the same name as another lambda parameter.
* Local variables inside the lambda body follow normal block scoping.

### C. `this`, Instance Members, and Static Members
* **`this` inside a lambda** refers to the **enclosing instance**, not a new lambda object. `this.field`, `this.method()`, and unqualified `field` work as in surrounding code.
* Lambdas can modify instance and static fields of the enclosing class (mutability restrictions apply only to captured **local** variables).
* Static methods can create lambdas, but lambdas inside static contexts cannot access instance members unless an instance is referenced.
* **Lambda vs. anonymous class:** In an anonymous class, `this` refers to the anonymous instance and local variable shadowing rules differ slightly; in lambdas, `this` is lexically enclosing.

### D. Parameters and Local State
* Lambda parameters are like method parameters: they may be inferred/explicit, are local to the lambda, and cannot be reassigned if `final` (but non-final lambda parameters can be reassigned inside the body).
* No default values for lambda parameters or local variables.
* Lambdas cannot declare checked exceptions not declared by the functional interface method; must catch/handle otherwise.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int count = 1; Runnable r = () -> System.out.println(count);` | **Valid** | `count` is effectively final. |
| `int count = 1; Runnable r = () -> count++;` | **Compiler Error** | Cannot modify captured local variable. |
| `int count = 1; Runnable r = () -> {}; count = 2;` | **Compiler Error** | `count` is no longer effectively final at lambda creation. |
| `final int count = 1; IntSupplier s = () -> count;` | **Valid** | Explicit final local captured. |
| `int value = 10; IntStream.range(0, 3).forEach(value -> {});` | **Compiler Error** | Lambda parameter name conflicts with enclosing local `value`. |
| `class C { int x = 5; void m() { IntSupplier s = () -> x; } }` | **Valid** | Lambda reads instance field through enclosing `this`. |
| `class C { int x = 5; void m() { IntSupplier s = () -> { x++; return x; }; } }` | **Valid** | Instance field can be modified; not a captured local. |
| `class C { int x = 5; void m() { Runnable r = new Runnable() { int x = 9; public void run() { System.out.println(x); } }; r.run(); } }` | **Valid output:** `9` | Anonymous class field shadows enclosing field. |
| `class C { int x = 5; void m() { Runnable r = () -> System.out.println(x); } }` | **Valid output:** `5` | Lambda sees enclosing field, cannot declare field. |
| `static void m() { int x = 1; Runnable r = () -> System.out.println(x); }` | **Valid** | Local capture works in static context. |
| `static void m() { Runnable r = () -> System.out.println(instanceField); }` | **Compiler Error** | Static context has no enclosing instance for instance field. |
| `Consumer<Integer> c = p -> { p = 5; System.out.println(p); };` | **Valid** | Lambda parameter (non-final) can be reassigned. |
| `Consumer<Integer> c = (final int p) -> { p = 5; };` | **Compiler Error** | `final` lambda parameter cannot be reassigned. |
| Lambda uses `this` expecting enclosing instance | **Valid** | Lexical `this` refers to enclosing object. |
| Lambda calls `super.method()` | **Valid** | Refers to enclosing instance's superclass method. |
| Lambda captures a `for` loop variable declared outside and modified each iteration (`for (int i=0; ...; i++) { Runnable r = () -> System.out.println(i); }`) | **Compiler Error** | `i` is reassigned each iteration, not effectively final. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Effectively Final Capture
```java
import java.util.function.IntSupplier;

public class LambdaCaptureDemo {
    public static void main(String[] args) {
        int base = 10; // effectively final
        IntSupplier addTen = () -> base + 10;
        System.out.println(addTen.getAsInt()); // 20

        // base = 20; // if uncommented, lambda above would fail to compile
    }
}
```

### B. `this` and Enclosing Instance Fields
```java
import java.util.function.IntSupplier;

public class LambdaThisDemo {
    private int count = 5;

    public void run() {
        IntSupplier read = () -> this.count;
        Runnable increment = () -> { count++; };
        increment.run();
        System.out.println(read.getAsInt()); // 6
        System.out.println(this.count);      // 6
    }

    public static void main(String[] args) {
        new LambdaThisDemo().run();
    }
}
```

### C. Shadowing and Capture Traps
```java
import java.util.function.IntSupplier;

public class LambdaVariableTraps {
    private int value = 100;

    public void demo() {
        int local = 1;

        // DOES NOT COMPILE: lambda parameter shadows enclosing local variable
        // IntSupplier bad = local -> local;

        // Valid: lambda parameter may shadow a field name
        IntSupplier shadowField = value -> value + 1;
        System.out.println(shadowField.getAsInt()); // 101 (parameter, not field)

        // Capturing local works only if effectively final
        IntSupplier good = () -> local;
        System.out.println(good.getAsInt()); // 1

        // DOES NOT COMPILE: modifying captured local
        // Runnable bad2 = () -> { local++; };

        // Valid: modifying instance field
        Runnable mutateField = () -> value++;
        mutateField.run();
        System.out.println(value); // 101
    }

    public static void main(String[] args) {
        new LambdaVariableTraps().demo();
    }
}
```
