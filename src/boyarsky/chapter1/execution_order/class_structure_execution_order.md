# Class Structure & Execution Order (OCP Java SE 21 | 1Z0-830)

## 1. Core Class Components & File Organization
* **Class**: Blueprint for creating objects (runtime instances in memory on the heap).
* **Reference**: Variable that points to an object in memory (or `null`).
* **Primary instance-level components**:
  * **Fields (instance variables)**: Hold object state; receive default values if not explicitly initialized.
  * **Methods**: Define behavior operating on object state.
  * **Instance initializer blocks**: Standalone `{ ... }` blocks directly inside the class body (outside any method); run every time an object is instantiated.
  * **Constructors**: Special blocks named identically to the class with **no return type**; complete object setup when called with `new`.
* **Source file element order** (order matters for top-level elements):
  1. `package` declaration (optional; must be first non-comment statement if present).
  2. `import` statements (optional; must follow `package` and precede class declaration).
  3. Class declaration (fields, methods, initializers, and constructors may appear in **any order** inside the class body).
* **Program entry point**: `public static void main(String[] args)` (arguments passed after class name are indexed starting at `0`).

---

## 2. Object Instantiation & Execution Order
When `new ClassName()` executes, Java runs initialization code in a strict, predictable sequence:

| Step | What Runs | Ordering Rule |
| :---: | :--- | :--- |
| **1** | Instance field declarations & instance initializer blocks `{ ... }` | Strictly **top-to-bottom** in the exact order they appear in the source file. |
| **2** | Constructor body | Runs **only after** all instance fields and instance initializer blocks complete. |

* **Key rule**: Even if a constructor is written at the **top** of the class file, it still executes **last**.
* **Default field values** (applied before explicit initializers/constructors run if not explicitly assigned):
  * Numeric primitives (`int`, `double`, etc.): `0` / `0.0`
  * `boolean`: `false`
  * Reference types (e.g., `String`, custom classes): `null`

---

## 3. Forward References (OCP Exam Trap)
Inside an instance initializer block, whether referencing a field declared **later** in the source file compiles depends on whether you are **reading** or **writing**:

| Action Before Field Declaration | Outcome | Explanation |
| :--- | :--- | :--- |
| **Reading** the field (e.g., `System.out.println(name);`) | **Compiler Error** | Illegal forward reference (`cannot reference a field before it is defined`). |
| **Writing** (assigning) to the field (e.g., `number = 4;`) | **Valid** | Allowed by Java; however, the field's own initializer expression (e.g., `private int number = 3;`) will **overwrite** it when execution reaches that declaration line. |

---

## 4. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome |
| :--- | :--- |
| Constructor placed above fields and instance initializer blocks | **Valid** — fields & initializers run top-to-bottom first, then constructor |
| Writing to a field in an instance initializer block before its declaration line | **Valid** — overwritten when execution reaches the field declaration's initializer |
| Reading a field in an instance initializer block before its declaration line | **Compiler Error** (`illegal forward reference`) |
| Placing `package` after `import` or after the class declaration | **Compiler Error** |
| Invoking a method or accessing a field on a `null` reference | **Runtime Exception** (`NullPointerException`) |

---

## 5. Code Snippets & Edge-Case Examples

### Core Working Syntax: Constructor & Top-to-Bottom Execution Order
```java
public class Chick {
    private String name = "Fluffy";

    {
        System.out.println("setting field");
    }

    public Chick() {
        name = "Tiny";
        System.out.println("setting constructor");
    }

    public static void main(String[] args) {
        Chick chick = new Chick();
        System.out.println(chick.name);
        // Output:
        // setting field
        // setting constructor
        // Tiny
    }
}
```

### Edge Case: Constructor Declared Before Fields and Initializers
```java
public class Egg {
    public Egg() {
        number = 5; // Runs LAST despite appearing at the top
    }

    public static void main(String[] args) {
        Egg egg = new Egg();
        System.out.println(egg.number); // Output: 5
    }

    private int number = 3; // Runs 1st
    { number = 4; }         // Runs 2nd
}
```

### Edge Case & Compiler Trap: Forward References (Write vs. Read)
```java
public class OrderTrap {
    {
        // System.out.println(number); // DOES NOT COMPILE: illegal forward reference (reading before declaration)
        number = 4;                    // Valid: writing before declaration is permitted
    }

    private int number = 3;            // Overwrites 4 with 3

    public OrderTrap() {
        number = 5;                    // Runs last, overwrites 3 with 5
    }

    public static void main(String[] args) {
        OrderTrap trap = new OrderTrap();
        System.out.println(trap.number); // Output: 5
    }
}
```

### Runtime Trap: Null Reference Access
```java
public class NullReferenceTrap {
    private int count = 1;

    public static void main(String[] args) {
        NullReferenceTrap ref = null;
        System.out.println(ref.count); // Compiles, throws NullPointerException at runtime
    }
}
```