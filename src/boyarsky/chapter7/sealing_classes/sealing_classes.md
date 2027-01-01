# Sealing Classes (OCP Java SE 21 | 1Z0-830)

**Chapter 7: Beyond Classes** | Scope: `sealed` classes/interfaces, `permits`, permitted subclass rules, module/package constraints, and switch exhaustiveness.

---

## 1. Core Concepts & Exam Rules

### A. `sealed`, `non-sealed`, and `permits`
* **`sealed` class/interface:** Restricts which classes/interfaces may directly extend/implement it.
* **`permits` clause:** Lists the allowed **direct subclasses**. Syntax:
  ```java
  public sealed class Vehicle permits Car, Truck { }
  final class Car extends Vehicle { }
  non-sealed class Truck extends Vehicle { }
  ```
* **Permitted subclass must be declared directly under the sealed type** and must be one of:
  1. `final` (cannot be extended further),
  2. `sealed` (restricts its own subclasses),
  3. `non-sealed` (reopens inheritance).
* **Missing subclass modifier:** A permitted subclass that is neither `final`, `sealed`, nor `non-sealed` → **Compiler Error**.
* **Indirect subclass rule:** Only **direct** subclasses must be listed in `permits`; subclasses of a `non-sealed` subclass are unrestricted.

### B. `permits` Clause Rules
* **Optional in same compilation unit:** If all permitted subclasses are declared in the **same source file** as the sealed type, `permits` may be omitted; compiler infers them.
* **Explicit permits:** Must name direct subclasses; a class not listed cannot extend the sealed type → compiler error.
* **Permitted type must actually extend/implement:** Listing a class in `permits` that does not directly extend/implement the sealed type → compiler error.
* **Duplicate/invalid permits:** Duplicates or naming a non-subclass is a compiler error.
* **Sealed interface:** Allowed; permitted implementers follow the same `final`/`sealed`/`non-sealed` rule. Interfaces may extend a sealed interface only if they are permitted and themselves `sealed`/`non-sealed`.
* **Records and enums:** Implicitly `final`, so they can be permitted subclasses without an explicit modifier; enums can implement a sealed interface when permitted.

### C. Module and Package Constraints
* **Same module:** In a named module, a sealed type and its direct permitted subclasses must belong to the **same module** (but may be in different packages).
* **Unnamed module:** Direct subclasses must be in the **same package** as the sealed type.
* **Accessibility:** Permitted subclasses must be accessible to the sealed type (same module/package rules and visibility).

### D. Sealing and Pattern Matching / `switch`
* **Exhaustiveness:** A pattern-matching `switch` over a **sealed** hierarchy can be exhaustive without a `default` if all permitted subtypes are covered by patterns.
* **`non-sealed` permitted subtypes:** A `non-sealed` subtype can have arbitrary subclasses. A pattern matching that non-sealed **supertype** still covers all its descendants; a switch that tries to enumerate only its specific subclasses without covering the non-sealed supertype is not exhaustive and requires a `default` or broader pattern.
* **Permits with nested classes:** Permitted subclasses can be top-level or nested types if accessible and properly declared.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `sealed class Shape permits Circle {}` with `final class Circle extends Shape {}` | **Valid** | Permitted direct subclass is `final`. |
| Permitted subclass without `final`, `sealed`, or `non-sealed` | **Compiler Error** | Every direct subclass must choose finality or reopened inheritance. |
| `sealed class A permits B {}` and `class C extends A {}` | **Compiler Error** | `C` is not permitted to extend `A`. |
| `sealed class A permits B {}` but `B` does not extend `A` | **Compiler Error** | Permitted type must be a direct subclass. |
| `sealed interface I permits Impl {}` with `non-sealed class Impl implements I {}` | **Valid** | Permitted implementation appropriately marked. |
| `sealed class A permits B {}` with `final class B extends A {}` in a named module, different package | **Valid** | Same module but different package allowed in named modules. |
| Sealed class and subclass in different packages in the **unnamed module** | **Compiler Error** | Unnamed module requires same package. |
| `sealed class A permits B {}` with `final class B extends A {}` in same `.java` file, `permits` omitted | **Valid** | Compiler infers permitted subclasses in same source file. |
| `sealed class A permits A {}` (self-permit) | **Compiler Error** | A class cannot permit itself; invalid/cyclic permits. |
| `sealed class A permits B {}` with `final class B extends A {}` and `class C extends B {}` | **Compiler Error** | `B` is final; cannot be extended. |
| `non-sealed class B extends A {}` then `class C extends B {}` | **Valid** | `non-sealed` reopens subclassing; `C` need not be permitted by `A`. |
| Exhaustive switch covering all permitted subtypes without `default` | **Valid** | Compiler knows permitted subtypes. |
| Switch covering non-sealed permitted subtype by its supertype pattern | **Valid** | Pattern for the non-sealed type matches all of its subclasses. |
| Switch enumerating only specific subclasses of a non-sealed subtype, omitting its supertype and `default` | **Compiler Error** | Not exhaustive because the non-sealed subtype may have arbitrary subclasses. |
| `sealed` type with permitted subclass in a different package of a named module but inaccessible | **Compiler Error** | Permitted subtype must be accessible to sealed type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Sealed Interface and Permitted Subtypes
```java
sealed interface Payment permits CardPayment, CashPayment {
    double amount();
}

final class CardPayment implements Payment {
    private final double amount;
    CardPayment(double amount) { this.amount = amount; }
    public double amount() { return amount; }
}

non-sealed class CashPayment implements Payment {
    public double amount() { return 0.0; }
}

class MobilePayment extends CashPayment {
    public double amount() { return 5.0; }
}

public class SealedDemo {
    static String describe(Payment p) {
        return switch (p) {
            case CardPayment c -> "card: " + c.amount();
            case CashPayment c -> "cash or mobile: " + c.amount();
        }; // exhaustive: CardPayment is final, and CashPayment pattern matches all CashPayment subclasses
    }

    public static void main(String[] args) {
        System.out.println(describe(new CardPayment(10.0)));
    }
}
```

### B. Sealed Class with `final` and `sealed` Subclasses
```java
sealed class Shape permits Circle, Polygon {
    abstract double area();
}

final class Circle extends Shape {
    private final double radius;
    Circle(double radius) { this.radius = radius; }
    double area() { return Math.PI * radius * radius; }
}

sealed class Polygon extends Shape permits Triangle {
    double area() { return 0; }
}

final class Triangle extends Polygon {
    private final double base, height;
    Triangle(double base, double height) { this.base = base; this.height = height; }
    double area() { return 0.5 * base * height; }
}

public class SealedClassDemo {
    static double totalArea(Shape shape) {
        return switch (shape) {
            case Circle c -> c.area();
            case Polygon p -> p.area();
        };
    }

    public static void main(String[] args) {
        System.out.println(totalArea(new Triangle(4, 3))); // 6.0
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class SealedTraps {
    // DOES NOT COMPILE: permitted class missing final/sealed/non-sealed
    // sealed class Bad permits Child {}
    // class Child extends Bad {}

    // DOES NOT COMPILE: subclass not permitted
    // sealed class A permits B {}
    // final class B extends A {}
    // class C extends A {}

    // Valid: all subclasses in same source file; permits optional
    sealed interface Marker permits ImplA, ImplB { }
    static final class ImplA implements Marker { }
    static non-sealed class ImplB implements Marker { }

    static class ExtendedImplB extends ImplB { } // allowed by non-sealed

    public static void main(String[] args) {
        System.out.println(new ExtendedImplB() instanceof Marker); // true
    }
}
```
