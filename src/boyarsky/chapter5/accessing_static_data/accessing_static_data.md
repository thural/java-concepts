# Accessing Static Data (OCP Java SE 21 | 1Z0-830)

**Chapter 5: Methods** | Scope: Static fields and methods, class vs. instance access, static context restrictions, and static/instance traps.

---

## 1. Core Concepts & Exam Rules

### A. Static Fields and Methods
* **Static members belong to the class**, not to individual instances; all instances share one static field.
* **Access directions:**
  * Class name preferred: `ClassName.field`, `ClassName.method()`.
  * Instance reference also compiles: `object.staticField` / `object.staticMethod()` (style trap, not recommended).
  * Inside the same class: unqualified `staticField` / `staticMethod()` works.
* **Static methods cannot access instance members directly:** No `this`, no instance fields/methods unless they receive an instance reference.
* **Instance methods can access static members directly.**
* **Static initialization:** Static fields and `static { }` blocks run once per class loader, top-to-bottom, before instance creation.
* **`static` on local variables:** Not allowed (`static int x;` inside a method → compiler error).
* **Static fields get default values** if not explicitly initialized (`0`, `false`, `null`).

### B. Static Imports and Static Final Constants
* **Static import:** `import static java.lang.Math.PI;` allows `PI` directly; `import static java.lang.Math.*;` imports all static members.
* **Static final constants:** `static final` compile-time constants (primitive/`String` constant expressions) may be inlined by the compiler; reading them does **not** initialize the declaring class.
* **Static final references:** `final` prevents reassigning the reference, not mutating the referenced object.
* **Static variables are shared:** Modifying a static field through one reference affects all references/instances.

### C. `static` Method Restrictions and Overriding/Hiding
* **No `this`/`super` in static context.**
* **Static methods cannot be overridden**, only **hidden** by a subclass method with the same signature; calling through a reference uses the **reference type** for static method resolution.
* **Mixing static and instance** methods with the same signature in parent/child → **Compiler Error**.
* **Constructors cannot be static.**
* **Static methods can be overloaded** but not overridden.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Counter.count` where `static int count;` | **Valid** | Access through class name. |
| `Counter c = new Counter(); c.count++;` | **Compiles** | Static field accessible through instance reference (shared state). |
| Calling instance method from `static main()` without object | **Compiler Error** | Non-static method cannot be referenced from static context. |
| `this` or `super` inside a static method | **Compiler Error** | No enclosing instance in static context. |
| `static int x = 1;` inside a method | **Compiler Error** | `static` not allowed on local variables. |
| `static int x;` field read before assignment | **Valid output:** `0` | Static fields receive default values. |
| `class Parent { static void m() {} } class Child extends Parent { void m() {} }` | **Compiler Error** | Instance method cannot hide/override static method. |
| `Parent p = new Child(); p.m();` where both define `static void m()` | **Valid — calls Parent.m()** | Static method selected by reference type; hiding not overriding. |
| `class C { static void m() { System.out.println(x); } int x; }` | **Compiler Error** | Static context cannot access instance field `x`. |
| `static final int X = 1;` accessed after modifying via reflection (not typical) | N/A | `final` cannot be reassigned normally; compiler error on assignment. |
| `static final List<String> L = new ArrayList<>(); L.add("a");` | **Valid** | Mutates object; does not reassign `final` reference. |
| `import static java.lang.Math.*; System.out.println(sqrt(16));` | **Valid output:** `4.0` | Static wildcard import. |
| `new Counter().staticMethod()` | **Compiles** | Legal but discouraged; class-qualified access is preferred. |
| `Counter c = null; c.staticMethod();` | **Valid — no NPE** | Static access uses compile-time type, not object. |
| `Counter c = null; c.instanceMethod();` | **Runtime Exception** | `NullPointerException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Shared Static State
```java
public class StaticDataDemo {
    static class Counter {
        static int total = 0; // shared by all instances
        int id;

        Counter() {
            id = ++total;
        }
    }

    public static void main(String[] args) {
        Counter a = new Counter();
        Counter b = new Counter();
        System.out.println(a.id + " " + b.id); // 1 2
        System.out.println(Counter.total);      // 2
        System.out.println(a.total);            // 2 (legal but discouraged)
    }
}
```

### B. Static Methods, Static Imports, and Null Access
```java
import static java.lang.Math.max;
import static java.lang.Math.min;

public class StaticMethodDemo {
    static int value = 10;

    static int getValue() {
        return value;
    }

    public static void main(String[] args) {
        System.out.println(getValue()); // 10
        System.out.println(max(3, 7));  // 7
        System.out.println(min(3, 7));  // 3

        StaticMethodDemo ref = null;
        System.out.println(ref.getValue()); // 10: static access does not dereference ref
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class StaticTraps {
    int instanceValue = 5;
    static int staticValue = 10;

    static void badStatic() {
        // System.out.println(instanceValue); // DOES NOT COMPILE: non-static variable
        // System.out.println(this);          // DOES NOT COMPILE: no this in static context
        System.out.println(staticValue);      // Valid
    }

    void instanceMethod() {
        System.out.println(instanceValue + staticValue); // Valid: instance can access both
    }

    // static int local; // DOES NOT COMPILE at local scope: static not allowed on locals

    public static void main(String[] args) {
        StaticTraps t = new StaticTraps();
        t.instanceMethod();
        badStatic();
    }
}
```
