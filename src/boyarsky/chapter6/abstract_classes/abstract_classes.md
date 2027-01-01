# Creating Abstract Classes (OCP Java SE 21 | 1Z0-830)

**Chapter 6: Class Design** | Scope: Abstract classes and methods, subclass obligations, modifier conflicts, constructors, and polymorphism traps.

---

## 1. Core Concepts & Exam Rules

### A. Abstract Classes and Methods
* **`abstract` class:** A class declared with `abstract`; it **cannot be instantiated** with `new`, but can be subclassed.
* **`abstract` method:** A method declared with `abstract` and **no method body**; subclasses must implement it unless the subclass is also `abstract`.
* **Placement rule:** A class containing at least one `abstract` method must itself be declared `abstract`.
* **Instantiation rules:**
  * `new AbstractClass()` → **Compiler Error**.
  * Can declare a reference of the abstract type and assign a concrete subclass instance: `AbstractClass ref = new ConcreteSubclass();`.
* **Abstract classes can contain:**
  * Instance/static fields (including `final` fields).
  * Constructors (invoked via `super(...)` when a subclass is instantiated).
  * Concrete methods, static methods, initializer blocks, nested types.
* **Abstract methods cannot be:** `private`, `static`, `final`, or `native` (they must be overridden by subclasses, so private/static/final conflict; `native`/`abstract` also conflict).
* **Abstract method modifiers allowed:** `public`, `protected`, package-private (omitted); access cannot reduce visibility when overridden.
* **Concrete subclass obligations:** A non-abstract subclass must implement **all** inherited abstract methods (including from interfaces); otherwise the subclass itself must be declared `abstract`.

### B. Abstract Class vs. Concrete Class vs. Interface
| Feature | Abstract class | Concrete class | Interface |
| :--- | :--- | :--- | :--- |
| Can be instantiated with `new` | No | Yes | No |
| Can have constructors | Yes | Yes | No |
| Can have instance fields | Yes | Yes | No (fields are implicitly `public static final`) |
| Can have abstract methods | Yes (optional) | No | Yes (implicitly `public abstract` unless default/static/private) |
| Can have concrete methods | Yes | Yes | Yes (`default`/`static`/`private`) |
| Multiple inheritance of type | Single class extends | Single class extends | Multiple interfaces implements |
| Can be `final` | No (`abstract final` conflict) | Yes | No |

### C. Abstract Methods and Overriding Rules
* **No body:** `abstract void run();` ends with semicolon; adding `{ }` → compiler error.
* **Overriding abstract method:** Concrete subclass implementation must:
  * Use a compatible return type (covariant allowed).
  * Not reduce visibility (e.g., cannot implement `public` abstract method with package-private/protected).
  * Not throw broader checked exceptions than declared.
* **Abstract class with no abstract methods:** Legal; still cannot be instantiated.
* **`final` + `abstract` class:** Compiler error (`final` prevents subclassing, `abstract` requires subclassing).
* **Redundant `abstract` in interfaces:** Methods in interfaces are implicitly `abstract` (except default/static/private); `abstract` modifier on interface methods is redundant but allowed.

### D. Constructors and Initialization
* Abstract classes **can have constructors**; they run when a concrete subclass is instantiated.
* `super(...)` in subclass constructor invokes abstract superclass constructor.
* Order remains: superclass static → subclass static → superclass instance init/constructor → subclass instance init/constructor.
* Even though abstract class cannot be instantiated directly, its constructor executes as part of subclass instantiation.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `abstract class Shape { }` then `new Shape()` | **Compiler Error** | Cannot instantiate abstract class. |
| `abstract class Shape { abstract void draw(); }` | **Valid** | Abstract method declaration allowed. |
| `class Circle extends Shape { }` (no `draw()`) | **Compiler Error** | Concrete subclass must implement abstract method. |
| `abstract class Base { abstract void run(); }` and `class Child extends Base { void run() {} }` | **Valid** | Package-private implementation matches package-private abstract method. |
| `abstract class Base { public abstract void run(); }` and child implements `void run() {}` | **Compiler Error** | Cannot reduce visibility of overridden `public` method. |
| `abstract void work() { }` | **Compiler Error** | Abstract method cannot have a body. |
| `abstract class A { private abstract void work(); }` | **Compiler Error** | Private abstract method cannot be overridden. |
| `abstract class A { static abstract void work(); }` | **Compiler Error** | Static and abstract conflict. |
| `abstract class A { final abstract void work(); }` | **Compiler Error** | Final and abstract conflict. |
| `abstract final class A { }` | **Compiler Error** | Final class cannot be abstract. |
| `abstract class A { A() { System.out.println("A"); } }` with `class B extends A { B() { System.out.println("B"); } }` | **Valid output:** `A` then `B` | Superclass constructor runs before subclass constructor. |
| `abstract class A { int count; }` with subclass `new B()` | **Valid** | Abstract class can have instance fields; subclass accesses inherited state. |
| `Shape s = new Circle(); s.draw();` | **Valid — polymorphic call** | Runtime object `Circle` method invoked. |
| Abstract class implementing interface but not implementing methods | **Must be `abstract`** | Compiler requires class abstract if it leaves interface methods unimplemented. |
| `class Bad extends AbstractClass { /* implements method with broader checked exception */ }` | **Compiler Error** | Overriding method cannot add broader checked exceptions. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Abstract Class and Concrete Subclass
```java
abstract class Shape {
    protected String name;

    Shape(String name) {
        this.name = name;
        System.out.println("Shape constructor: " + name);
    }

    public abstract double area();

    public void describe() {
        System.out.println(name + " area=" + area());
    }
}

class Rectangle extends Shape {
    private final double width;
    private final double height;

    Rectangle(double width, double height) {
        super("Rectangle");
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }
}

public class AbstractDemo {
    public static void main(String[] args) {
        Shape shape = new Rectangle(4, 5); // reference type abstract, object concrete
        shape.describe();                  // Rectangle area=20.0
        // Output:
        // Shape constructor: Rectangle
        // Rectangle area=20.0
    }
}
```

### B. Abstract Superclass with Shared Concrete Behavior
```java
abstract class Vehicle {
    private int speed;

    void setSpeed(int speed) {
        this.speed = speed;
    }

    int getSpeed() {
        return speed;
    }

    abstract void move();
}

class Bicycle extends Vehicle {
    @Override
    void move() {
        System.out.println("Pedaling at " + getSpeed());
    }
}

public class VehicleDemo {
    public static void main(String[] args) {
        Bicycle bike = new Bicycle();
        bike.setSpeed(15);
        bike.move(); // Pedaling at 15
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class AbstractTraps {
    // DOES NOT COMPILE: abstract class cannot be final
    // abstract final class BadFinal { }

    // DOES NOT COMPILE: abstract method cannot have body
    // abstract void badMethod() { }

    // DOES NOT COMPILE: instance of abstract class
    // abstract class Base { }
    // Base b = new Base();

    // Valid: abstract class with no abstract methods still cannot be instantiated
    static abstract class Marker { }

    // Valid: concrete subclass must implement all abstract methods
    static abstract class Base {
        public abstract void run();
    }

    static class Good extends Base {
        public void run() {
            System.out.println("running");
        }
    }

    // DOES NOT COMPILE: missing run()
    // static class Bad extends Base { }

    public static void main(String[] args) {
        Base ref = new Good();
        ref.run(); // running
    }
}
```
