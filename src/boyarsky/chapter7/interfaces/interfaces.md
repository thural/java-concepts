# Implementing Interfaces (OCP Java SE 21 | 1Z0-830)

**Chapter 7: Beyond Classes** | Scope: Interface declarations, implicit modifiers, abstract/default/static/private methods, multiple inheritance, and implementation traps.

---

## 1. Core Concepts & Exam Rules

### A. Interface Declaration and Implicit Modifiers
* Declared with `interface Name { ... }`; top-level interfaces may be `public` or package-private (like classes).
* **Implicit modifiers on interfaces:** `abstract` is implicit; an interface cannot be instantiated with `new`.
* **Fields in interfaces:** Implicitly `public static final`; must be initialized at declaration. Cannot be instance fields, `protected`, `private`, or non-final.
* **Abstract methods in interfaces:** Implicitly `public abstract`; cannot be `protected`, `private`, `static`, or `final` when abstract.
* **`extends` with interfaces:** An interface may extend **multiple** interfaces (`interface A extends B, C {}`).
* **A class `implements` multiple interfaces:** Allowed; class may extend one class and implement many interfaces (`class X extends Y implements A, B`).

### B. Interface Methods (Java 21)
| Method Kind | Syntax | Rules |
| :--- | :--- | :--- |
| Abstract | `void run();` | Implicitly `public abstract`; must be implemented by concrete implementing class. |
| Default | `default void run() { ... }` | Concrete instance method with body; implementing classes inherit it; can be overridden. |
| Static | `static void helper() { ... }` | Belongs to interface; **not inherited** by implementing classes/subinterfaces; call with `InterfaceName.method()`. |
| Private | `private void helper() { ... }` | Must have a body; accessible only inside the interface (Java 9+); not inherited. |
| Private static | `private static void helper() { ... }` | Helper for static/default methods. |
| `Object` methods | Redeclaring `toString()`, `equals()`, `hashCode()` | Legal in interfaces; considered inherited from `Object`; implementing class must satisfy `Object` signatures. |

* **`default` method conflicts:** If a class implements two interfaces with conflicting default methods (same signature), the class must **override** the conflicting method (can delegate with `InterfaceName.super.method()`), otherwise **Compiler Error**.
* **Superclass wins:** If a superclass has a concrete method matching an interface default method, the superclass method wins; the interface default is not used.
* **More specific interface wins:** If interface `B extends A` and both declare same default method, the subinterface's default takes precedence.
* **`@Override`:** Optional on implemented abstract methods, valid/helpful on default overrides.

### C. Interface Inheritance and Casting
* **Multiple interface inheritance:** A class can be cast to any interface it implements; casting to an unrelated interface may compile but throw `ClassCastException` at runtime if the object does not implement it (unless class is `final` → compiler error).
* **Default method accessibility:** An implementing class inherits default methods as public members; cannot reduce visibility when overriding.
* **Fields are constants:** Access via `InterfaceName.FIELD`; accessible through implementing class names/instances but compile-time constant inlining can affect initialization triggers.
* **Functional interfaces:** Any interface with exactly one abstract method is a functional interface (default/static methods do not count); can be used with lambdas.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `interface A { void m(); }` and `class C implements A { public void m() {} }` | **Valid** | Concrete class implements abstract method. |
| `class C implements A { void m() {} }` (interface method implicit public) | **Compiler Error** | Cannot reduce visibility; implementation must be `public`. |
| `class C implements A { }` (missing `m()`) | **Compiler Error** | Concrete class must implement all abstract interface methods. |
| `abstract class C implements A { }` | **Valid** | Abstract class may leave interface methods unimplemented. |
| `interface A { int X; }` | **Compiler Error** | Interface field must be initialized; implicitly `public static final`. |
| `interface A { private int x; }` | **Compiler Error** | Interface fields cannot be private; and private methods require body. |
| `interface A { void m(); } class C implements A { public void m() {} public void m(int x) {} }` | **Valid** | Overloads allowed. |
| `interface A { default void m() {} } interface B { default void m() {} } class C implements A, B {}` | **Compiler Error** | Conflicting default methods; class must override `m()`. |
| `class C implements A, B { public void m() { A.super.m(); } }` | **Valid** | Explicit interface default invocation resolves conflict. |
| `interface A { static void s() {} } class C implements A { void call() { s(); } }` | **Compiler Error** | Interface static methods are not inherited; must use `A.s()`. |
| `interface A { default void m() {} } class C implements A { void m() {} }` | **Compiler Error** | Override cannot reduce `public` visibility. |
| `A a = new C(); a.m();` | **Valid** | Polymorphic interface reference invokes implementing class method. |
| Class implements interface but does not provide required method and is concrete | **Compiler Error** | Unimplemented abstract method. |
| Casting a `final` class reference to an interface it does not implement | **Compiler Error** | Compiler knows no subclass can implement interface. |
| Casting a non-`final` class reference to unrelated interface | **Compiles; `ClassCastException` at runtime** | Object's actual class does not implement interface. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Abstract and Default Methods
```java
interface Animal {
    String CATEGORY = "animal"; // public static final

    String sound(); // public abstract

    default void describe() {
        System.out.println(CATEGORY + ": " + sound());
    }

    static void info() {
        System.out.println("Animal interface");
    }
}

class Dog implements Animal {
    @Override
    public String sound() {
        return "woof";
    }
}

public class InterfaceDemo {
    public static void main(String[] args) {
        Animal dog = new Dog();
        dog.describe();       // animal: woof
        Animal.info();        // Animal interface
        System.out.println(Animal.CATEGORY); // animal
    }
}
```

### B. Multiple Interfaces and Default Conflict Resolution
```java
interface Flyer {
    default String action() { return "fly"; }
}

interface Swimmer {
    default String action() { return "swim"; }
}

class Duck implements Flyer, Swimmer {
    @Override
    public String action() {
        return Flyer.super.action() + " and " + Swimmer.super.action();
    }
}

public class MultipleInterfaceDemo {
    public static void main(String[] args) {
        Duck duck = new Duck();
        System.out.println(duck.action()); // fly and swim
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class InterfaceTraps {
    interface A { void work(); }
    interface B { default void work() { System.out.println("B"); } }

    // DOES NOT COMPILE: ambiguous default methods
    // class Bad implements B, C {}

    // DOES NOT COMPILE: implementation must be public
    // class Bad2 implements A { void work() {} }

    // Valid abstract class leaving method unimplemented
    static abstract class Partial implements A { }

    // Valid concrete implementation
    static class Good implements A {
        public void work() { System.out.println("worked"); }
    }

    public static void main(String[] args) {
        new Good().work(); // worked
        // A.staticMethod call required; static interface methods are not inherited
    }
}
```
