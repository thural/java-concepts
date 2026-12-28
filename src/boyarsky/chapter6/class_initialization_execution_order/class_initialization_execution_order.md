# Class Initialization & Execution Order (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Single-Class Initialization Order
When a class is initialized and instantiated, Java executes its members in a strict sequence regardless of where they appear in the source file:

1. **Class (`static`) initialization** *(at most once per class loader, before any instance is created)*:
   - `static` field declarations and `static { ... }` initializer blocks run **top-to-bottom** in exact source-file order.
2. **Instance initialization** *(runs on every `new ClassName()`)*:
   - Instance field declarations and instance initializer blocks (`{ ... }`) run **top-to-bottom** in exact source-file order.
   - The **constructor body** runs **last** — only after all instance fields and instance initializer blocks finish.

* **Source order vs. execution order:** Placing a constructor above fields or initializer blocks does **not** make it run earlier; the constructor body always executes last.
* **Default field values:** Numeric primitives (`0` / `0.0`), `boolean` (`false`), and reference types (`null`) are applied before explicit initializers and constructors run.

---

### B. Inheritance Hierarchy Execution Order (`Child extends Parent`)
Assuming neither `Parent` nor `Child` has been initialized yet, executing `new Child()` runs in **two phases**, strictly **top-down** (`Object` → `Parent` → `Child`):

| Step | Phase | Scope | What Runs | Frequency |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Static | `Parent` | `static` field initializers + `static { }` blocks (source order) | Once |
| **2** | Static | `Child` | `static` field initializers + `static { }` blocks (source order) | Once |
| **3** | Instance | `Parent` | Instance field initializers + `{ }` blocks (source order) | Every `new Child()` |
| **4** | Instance | `Parent` | Constructor body (after `super()` / `this()` resolves) | Every `new Child()` |
| **5** | Instance | `Child` | Instance field initializers + `{ }` blocks (source order) | Every `new Child()` |
| **6** | Instance | `Child` | Constructor body (after `super()` / `this()` resolves) | Every `new Child()` |

* **Subsequent `new Child()` calls:** Steps 1–2 are **skipped**; only steps 3–6 repeat.
* **Constructor chaining (`this()` / `super()`):** Every constructor begins with `this(...)` or `super(...)` (the compiler inserts `super()` if omitted). The call chain traces **upward** to the superclass before constructor bodies unwind **top-down**.

---

### C. When Class Initialization Actually Triggers
A class is initialized (running its `static` fields and `static { }` blocks) **only when actively used**:

| Action | Triggers Initialization? | Notes |
| :--- | :--- | :--- |
| `new MyClass()` | **Yes** | Initializes superclass hierarchy first, then `MyClass`. |
| Calling a `static` method declared on `MyClass` | **Yes** | Runs static initialization before method body. |
| Reading/writing a non-constant `static` field declared on `MyClass` | **Yes** | Only the **declaring** class is guaranteed to initialize. |
| Running JVM entry point (`main()`) | **Yes** | The class containing `main()` initializes before `main()` starts. |
| Initializing a subclass (`Child`) | **Yes** | Superclass (`Parent`) always initializes before `Child`. |
| `Class.forName("pkg.MyClass", true, loader)` | **Yes** | Explicit reflective initialization. |
| Unused `import pkg.MyClass;` | **No** | Compile-time name resolution only; emits no runtime logic. |
| Declaring a reference/parameter (`MyClass ref;`) | **No** | Merely naming the type does not initialize it. |
| Class literal (`MyClass.class`) | **No** | Obtains the `Class` token without running static initializers. |
| Reading a compile-time constant `static final` primitive/`String` | **No** | Usually folded in at compile time. |
| Referencing an inherited static member (`Child.PARENT_STATIC`) | **`Parent` only** | Initializes the declaring superclass, not necessarily `Child`. |

---

### D. Forward References & `final` Field Rules
* **Forward references in initializer blocks:**
  * **Write-only** assignment before a field's declaration (`x = 4;` above `int x = 3;`) **compiles**, though the declaration initializer later **overwrites** it with `3`.
  * **Reading** a field before its declaration (`System.out.println(x);` above `int x = 3;`) causes a **Compiler Error** (`illegal forward reference`).
* **`final` static fields:** Must be assigned **exactly once** — at declaration or in a `static { }` block. Never in a constructor.
* **`final` instance fields:** Must be assigned **exactly once** — at declaration, in an instance `{ }` block, or in every non-delegating constructor path (one that does not call `this(...)`).

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Constructor declared above fields and `{ }` blocks | **Valid Output** | Fields and `{ }` blocks still run first, then constructor. |
| `x = 4;` in `{ }` before `private int x = 3;` | **Valid Output** | Write-before-declaration compiles; overwritten to `3`. |
| `System.out.println(x);` in `{ }` before `private int x = 3;` | **Compiler Error** | `illegal forward reference`. |
| `static final int X;` never assigned in declaration or `static { }` | **Compiler Error** | `variable X might not have been initialized`. |
| `static final int X = 1;` reassigned in `static { }` | **Compiler Error** | `cannot assign a value to final variable X`. |
| `final` instance field assigned in both `{ }` and constructor | **Compiler Error** | `variable might already have been assigned`. |
| `Child` constructor omits `super(...)` when `Parent` has no no-arg constructor | **Compiler Error** | Compiler inserts `super()`, which does not match any `Parent` constructor. |
| Calling `this(...)` or `super(...)` after another statement | **Compiler Error** | Explicit constructor invocation must be the first statement. |
| Accessing a static field via a `null` reference (`s.COUNT`) | **Valid Output** | Static access uses the compile-time reference type; no `NullPointerException`. |
| Accessing an instance field or method via a `null` reference | **Runtime Exception** | Throws `NullPointerException`. |
| Unused `import` statement | **Valid Output** | Never triggers class initialization. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Full `Parent` → `Child` Static and Instance Execution Order
```java
class Parent {
    static {
        System.out.print("P-S1 ");
    }

    static int parentStaticField = init("P-SF ");

    {
        System.out.print("P-I1 ");
    }

    int parentInstanceField = init("P-IF ");

    Parent() {
        System.out.print("P-C ");
    }

    static int init(String label) {
        System.out.print(label);
        return 1;
    }
}

public class Child extends Parent {
    static {
        System.out.print("C-S1 ");
    }

    static int childStaticField = init("C-SF ");

    {
        System.out.print("C-I1 ");
    }

    int childInstanceField = init("C-IF ");

    Child() {
        System.out.print("C-C ");
    }

    public static void main(String[] args) {
        new Child(); // Output: P-S1 P-SF C-S1 C-SF P-I1 P-IF P-C C-I1 C-IF C-C
        System.out.print("| ");
        new Child(); // Output: P-I1 P-IF P-C C-I1 C-IF C-C (static phase skipped)
    }
}
```

#### 2. Source Order vs. Execution Order (Constructor Written First)
```java
public class EggOrder {
    public EggOrder() {
        number = 5;
    }

    private int number = 3;

    {
        number = 4;
    }

    public static void main(String[] args) {
        EggOrder egg = new EggOrder();
        System.out.println(egg.number); // 5 (3 -> 4 -> 5)
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### 1. Forward References in Instance Initializer Blocks
```java
public class ForwardReferenceTrap {
    {
        // System.out.println(count); // DOES NOT COMPILE: illegal forward reference
        count = 4;                    // Valid write before declaration
    }

    private int count = 3;            // Overwrites 4 with 3

    public static void main(String[] args) {
        System.out.println(new ForwardReferenceTrap().count); // 3
    }
}
```

#### 2. `static final` Assignment Traps
```java
public class StaticFinalTraps {
    private static int mutableStatic;
    private static final int deferredFinal;
    private static final int inlineFinal = 3;
    // private static final int unassignedFinal; // DOES NOT COMPILE: never initialized

    static {
        mutableStatic = 1;
        deferredFinal = 2;
        // inlineFinal = 3;   // DOES NOT COMPILE: already assigned
        // deferredFinal = 4; // DOES NOT COMPILE: already assigned
    }
}
```

#### 3. Passive Use vs. Active Initialization & `null` Static Access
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
        Helper unusedRef;                                    // Does NOT initialize Helper
        Class<?> token = Helper.class;                       // Does NOT initialize Helper
        System.out.println(Helper.COMPILE_TIME_CONST);       // Folded at compile time; does NOT initialize Helper
        System.out.println(Helper.runtimeStatic);            // Triggers initialization: prints "Helper initialized" then "10"

        Helper nullRef = null;
        System.out.println(nullRef.runtimeStatic);           // Valid: prints 10 (no NullPointerException)
    }
}
```