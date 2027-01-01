# Creating Nested Classes (OCP Java SE 21 | 1Z0-830)

**Chapter 7: Beyond Classes** | Scope: Static nested, inner (non-static), local, and anonymous classes, access rules, instantiation syntax, and traps.

---

## 1. Core Concepts & Exam Rules

### A. Types of Nested Classes
| Type | Declaration | Has Static Members? | Access to Enclosing Instance? | Instantiation |
| :--- | :--- | :---: | :---: | :--- |
| **Static nested class** | `static class N {}` inside class | Yes | No direct access | `Outer.N n = new Outer.N();` |
| **Inner class** | `class I {}` (non-static) inside class | Yes (Java 16+) | Yes, via `Outer.this` | `Outer o = new Outer(); Outer.I i = o.new I();` |
| **Local class** | `class L {}` inside method/block | Yes (Java 16+; local class itself cannot be `static`) | Yes if in instance context | Declared/instantiated inside method |
| **Anonymous class** | `new Type() { ... }` expression | Yes (Java 16+) | Yes if in instance context | Instantiated at expression site |

* **Access modifiers on nested classes:** All four allowed (`public`, `protected`, package-private, `private`) for member classes; local classes cannot have access modifiers.
* **Static nested class:** Behaves like a top-level class namespaced inside another; can have static and instance members; does not need an enclosing instance.
* **Inner class:** Associated with an enclosing instance; can access enclosing instance fields/methods including `private`; uses `Outer.this` to qualify.
* **Local class:** Declared inside a method/block; scope limited to that block; can access effectively final local variables and enclosing instance members; cannot be declared `static` (except static nested classes, not local classes).
* **Anonymous class:** One-off implementation/subclass; cannot be `abstract`/`final` explicitly? It is implicitly unnamed; can implement an interface or extend a class; can override methods; cannot declare constructors (but can use instance initializer blocks); captures effectively final locals.
* **`this` qualification:** Inside inner/anonymous class, `this` refers to the nested object; `Outer.this` refers to enclosing instance.

### B. Static Context and Access Rules
* **Static nested class** can be instantiated without an `Outer` instance and cannot directly access instance members of `Outer` unless given a reference.
* **Inner class** cannot declare static methods/fields before Java 16; Java 16+ allows static members in inner classes, but static members still cannot access enclosing instance variables directly.
* **Local and anonymous classes** can capture local variables only if they are **effectively final** (assigned once).
* **Access to private members:** Nested classes are members of enclosing class and can access `private` members of enclosing class; enclosing class can access private members of nested class.
* **`super` vs. `Outer.super`:** Inside inner class, `Outer.super.method()` accesses enclosing class's superclass method when needed.

### C. Instantiation Syntax and Runtime Behavior
* **Static nested:** `Outer.Inner obj = new Outer.Inner();`
* **Inner:** `Outer outer = new Outer(); Outer.Inner inner = outer.new Inner();`
* **Direct inner creation from outside:** `outer.new Inner()`; cannot do `new Outer.Inner()` for non-static inner.
* **Anonymous class:** `Runnable r = new Runnable() { public void run() { ... } };`
* **Local class:** `class Local { ... }` inside method; instantiate `new Local()` there.
* **Serialization/enclosing reference:** Non-static inner and anonymous classes hold an implicit reference to enclosing instance.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `class Outer { static class Nested {} }` then `new Outer.Nested()` | **Valid** | Static nested class needs no outer instance. |
| `class Outer { class Inner {} }` then `new Outer.Inner()` | **Compiler Error** | Non-static inner requires enclosing instance. |
| `Outer o = new Outer(); o.new Inner();` | **Valid** | Proper inner instantiation syntax. |
| `class Outer { static void m() { class Local {} } }` | **Valid** | Local class in static context allowed if it does not access instance state. |
| Local/anonymous class captures a local variable modified after creation | **Compiler Error** | Captured local must be effectively final. |
| Inner class accesses `Outer.this.field` | **Valid** | Explicit enclosing-instance reference. |
| Nested class declared `private` inside `Outer`; outside `Outer` accesses `new Outer().new PrivateNested()` | **Compiler Error** | `private` nested class not accessible outside `Outer`. |
| `class Outer { class Inner { static int x; } }` in Java 16+ | **Valid** (Java 16+) | Modern Java allows static members in inner classes; older rules differed. |
| `static class S` declared inside a method | **Compiler Error** | Local classes cannot be `static`. |
| Anonymous class with `new Interface() { ... }` missing required method | **Compiler Error** | Anonymous concrete class must implement all abstract methods. |
| Anonymous class attempting to declare a constructor | **Compiler Error** | Anonymous classes have no constructor declaration; use instance initializer. |
| `Outer.this` used inside static nested class | **Compiler Error** | No enclosing instance exists for static nested class. |
| Instantiating non-static inner class from static `main` without outer object | **Compiler Error** | Needs `outer.new Inner()`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Static Nested vs. Inner
```java
public class Outer {
    private int value = 10;

    static class StaticNested {
        int get() { return 42; }
    }

    class Inner {
        int get() {
            return value; // accesses enclosing instance field
        }
    }

    public static void main(String[] args) {
        Outer.StaticNested nested = new Outer.StaticNested();
        System.out.println(nested.get()); // 42

        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();
        System.out.println(inner.get()); // 10
    }
}
```

### B. Local and Anonymous Classes
```java
public class LocalAndAnonymousDemo {
    interface Greeter {
        String greet(String name);
    }

    public static void main(String[] args) {
        int prefixLength = 3; // effectively final for capture

        class LocalGreeter implements Greeter {
            public String greet(String name) {
                return name.substring(0, prefixLength);
            }
        }
        System.out.println(new LocalGreeter().greet("OCP")); // OCP

        Greeter anonymous = new Greeter() {
            public String greet(String name) {
                return "Hello, " + name;
            }
        };
        System.out.println(anonymous.greet("Java")); // Hello, Java
    }
}
```

### C. Edge Cases: `Outer.this` and Capture Traps
```java
public class NestedTraps {
    private String label = "outer";

    class Inner {
        private String label = "inner";

        void show() {
            System.out.println(label);        // inner
            System.out.println(this.label);   // inner
            System.out.println(NestedTraps.this.label); // outer
        }
    }

    public static void main(String[] args) {
        NestedTraps outer = new NestedTraps();
        outer.new Inner().show();

        // Local class capture trap:
        int count = 1;
        // count = 2; // if uncommented, capture below would fail: not effectively final
        class Local {
            int read() { return count; }
        }
        // count = 2; // DOES NOT COMPILE if capture is used after modification
        System.out.println(new Local().read()); // 1

        // Invalid inner instantiation:
        // NestedTraps.Inner bad = new NestedTraps.Inner(); // DOES NOT COMPILE
    }
}
```
