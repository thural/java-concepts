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

## 2. Class Initialization & Object Instantiation Order
When a class is initialized and objects are instantiated, Java runs initialization code in a strict, predictable sequence:

| Phase | Step | What Runs | Ordering Rule |
| :--- | :---: | :--- | :--- |
| **Class (`static`) initialization** | **1** | `static` field declarations & `static { ... }` initializer blocks | Strictly **top-to-bottom** in exact source-file order; runs **at most once per class loader** before any instance is created. |
| **Instance initialization** | **2** | Instance field declarations & instance initializer blocks `{ ... }` | Strictly **top-to-bottom** in exact source-file order; runs on **every** `new ClassName()`. |
| **Instance initialization** | **3** | Constructor body | Runs **only after** all instance fields and instance initializer blocks complete. |

* **Key rule**: Even if a constructor is written at the **top** of the class file, it still executes **last**.
* **Source order vs. execution order**: Static fields/blocks execute in source order relative to one another, and instance fields/blocks execute in source order relative to one another; neither runs during the other's phase.
* **Default field values** (applied before explicit initializers/constructors run if not explicitly assigned):
  * Numeric primitives (`int`, `double`, etc.): `0` / `0.0`
  * `boolean`: `false`
  * Reference types (e.g., `String`, custom classes): `null`

---

## 3. Forward References (OCP Exam Trap)
Inside an initializer block (instance `{ ... }` or `static { ... }`), whether referencing a field declared **later** in the source file compiles depends on whether you are **reading** or **writing**:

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
| Writing to a `static` field in a `static` initializer block before its declaration line | **Valid** — overwritten when execution reaches the static field declaration's initializer |
| Reading a `static` field in a `static` initializer block before its declaration line | **Compiler Error** (`illegal forward reference`) |
| Placing `package` after `import` or after the class declaration | **Compiler Error** |
| Invoking an instance method or accessing an instance field on a `null` reference | **Runtime Exception** (`NullPointerException`) |
| Accessing a `static` field via a `null` reference (`s.COUNT`) | **Valid** — static access uses the compile-time reference type; no `NullPointerException` |

---

## 5. Class Loading vs. Initialization Triggers
A class is initialized (running its `static` fields and `static { ... }` blocks) **only when actively used**:

| Action | Triggers Initialization? | Notes |
| :--- | :---: | :--- |
| `new MyClass()` | **Yes** | Initializes the superclass hierarchy first, then `MyClass`. |
| Calling a `static` method declared on `MyClass` | **Yes** | Runs static initialization before the method body. |
| Reading/writing a non-constant `static` field declared on `MyClass` | **Yes** | Only the **declaring** class is guaranteed to initialize. |
| Running the JVM entry point (`main()`) | **Yes** | The class containing `main()` initializes before `main()` starts. |
| Initializing a subclass (`Child`) | **Yes** | The superclass (`Parent`) always initializes before `Child`. |
| `Class.forName("pkg.MyClass", true, loader)` | **Yes** | Explicit reflective initialization. |
| Unused `import pkg.MyClass;` | **No** | Compile-time name resolution only; emits no runtime logic. |
| Declaring a reference or parameter (`MyClass ref;`) | **No** | Merely naming the type does not initialize it. |
| Class literal (`MyClass.class`) | **No** | Obtains the `Class` token without running static initializers. |
| Reading a compile-time constant `static final` primitive/`String` | **No** | Usually folded in at compile time. |
| Referencing an inherited static member (`Child.PARENT_STATIC`) | **Parent only** | Initializes the declaring superclass, not necessarily `Child`. |

---

## 6. Code Snippets & Edge-Case Examples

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

### Core Working Syntax: Static & Instance Initialization Order
```java
public class ClassInitializationOrder {
    static {
        System.out.println("static block");
    }

    static int staticField = init("static field");

    {
        System.out.println("instance block");
    }

    int instanceField = init("instance field");

    public ClassInitializationOrder() {
        System.out.println("constructor");
    }

    static int init(String label) {
        System.out.println(label);
        return 1;
    }

    public static void main(String[] args) {
        new ClassInitializationOrder();
        // Output:
        // static block
        // static field
        // instance block
        // instance field
        // constructor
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

### Edge Case & Compiler Trap: Static Forward References
```java
public class StaticForwardReference {
    static {
        // System.out.println(count); // DOES NOT COMPILE: illegal forward reference (reading before declaration)
        count = 4;                    // Valid: writing before declaration is permitted
    }

    private static int count = 3;     // Overwrites 4 with 3

    public static void main(String[] args) {
        System.out.println(count);    // Output: 3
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

### Edge Case: Passive Use vs. Active Initialization & `null` Static Access
```java
class Helper {
    static final int COMPILE_TIME_CONST = 42;
    static int runtimeStatic = 10;

    static {
        System.out.println("Helper initialized");
    }
}

public class InitializationTriggers {
    public static void main(String[] args) {
        Helper unusedRef;                              // Does NOT initialize Helper
        Class<?> token = Helper.class;                 // Does NOT initialize Helper
        System.out.println(Helper.COMPILE_TIME_CONST); // Folded at compile time; does NOT initialize Helper (prints 42)
        System.out.println(Helper.runtimeStatic);      // Triggers initialization: prints "Helper initialized" then 10

        Helper nullRef = null;
        System.out.println(nullRef.runtimeStatic);     // Valid: prints 10 (no NullPointerException)
    }
}
```