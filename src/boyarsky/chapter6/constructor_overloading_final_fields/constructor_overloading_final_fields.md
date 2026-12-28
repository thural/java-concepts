# Constructor Overloading & Final Fields (OCP Java SE 21 | 1Z0-830)

**Chapter 6: Class Design** | Scope: Overloaded constructors, explicit `this()` constructor chaining, default no-arg constructor rules, recursive cycle traps, and `final` instance/static field initialization rules.

---

## 1. Core Concepts & Exam Rules

### A. Constructor Overloading & Explicit `this()` Invocation
* **Constructor overloading:** Declaring multiple constructors in the same class with **different parameter lists** (different number, types, or order of parameters).
* **Delegation syntax:** Use `this(...)` to call another overloaded constructor in the same class.
  * Calling a constructor by its class name inside another constructor (e.g., `Hamster(weight);`) -> **Compiler Error**.
* **First-statement rule:** `this(...)` **must** be the very first non-comment statement inside the constructor body. Placing any statement before it (even `System.out.println(...)` or field assignments) -> **Compiler Error**.
* **Mutually exclusive with `super()`:** Because both `this(...)` and `super(...)` must be the first statement, a constructor may contain **at most one** of them.
* **No recursive cycles:** A constructor cannot call itself directly (`A()` -> `this()`) or indirectly (`A()` -> `this(1)` -> `this()`). The compiler detects cycles -> **Compiler Error**.
* **Default no-arg constructor rule:** The compiler automatically inserts a default no-arg constructor **only** if the class declares **zero** constructors of its own.

| Constructor Rule / Syntax | Valid? | Outcome / Exact Reason |
| :--- | :--- | :--- |
| `this(width, 10);` as the first statement | Yes | Valid constructor chaining |
| `System.out.println("init"); this(10);` | No | **Compiler Error:** `call to this must be first statement in constructor` |
| `super(); this(10);` (in same constructor) | No | **Compiler Error:** `this()` and `super()` cannot both appear |
| `Hamster(weight);` inside another constructor | No | **Compiler Error:** Cannot invoke constructor by class name; must use `this(...)` |
| `A()` calls `this(1)` and `A(int)` calls `this()` | No | **Compiler Error:** `recursive constructor invocation` |
| Class defines `Box(int w)` and caller invokes `new Box()` | No | **Compiler Error:** No default no-arg constructor is generated |

---

### B. Initializing `final` Instance Fields
* **Exact-once rule:** Every `final` instance field must be assigned a value **exactly once** before every constructor finishes executing—never zero times, never twice.
* **Execution order context:** Field declarations and instance initializer blocks `{ ... }` execute in top-to-bottom order **before** the constructor body runs.

| Initialization Location | Valid? | Key Rule / Exam Trap |
| :--- | :--- | :--- |
| **At field declaration** | Yes | Cannot be reassigned in an instance initializer or any constructor. |
| **In an instance initializer `{ ... }`** | Yes | Runs before constructors; cannot be reassigned in another initializer or constructor. |
| **In every non-delegating constructor** | Yes | Every constructor path that does **not** delegate via `this(...)` must assign it. |

* **Chained constructors (`this()`):** If Constructor A delegates to Constructor B via `this(...)`, Constructor B is responsible for assigning the `final` field. Constructor A **must not** also assign it -> **Compiler Error** (`variable might already have been assigned`).
* **Unassigned `final` field:** If *any* constructor path finishes without assigning a `final` instance field (and it was not assigned at declaration or in an instance initializer) -> **Compiler Error** (`variable might not have been initialized`).
* **`final` reference trap:** Marking a reference field `final` prevents **reassigning the reference**, **not** mutating the referenced object's internal state (e.g., `list.add(...)` on a `final List` is valid).

---

### C. Initializing `final` Static Fields
* **Exact-once rule:** Every `final` static field must be assigned a value **exactly once**—either at its declaration or in a `static { ... }` block. It can **never** be assigned in an instance initializer or constructor.
* **Execution order context:** Static field declarations and `static { ... }` blocks execute top-to-bottom **once per class loader** before any instance is created.

| Initialization Location | Valid? | Key Rule / Exam Trap |
| :--- | :--- | :--- |
| **At static field declaration** | Yes | Cannot be reassigned in a `static { ... }` block or constructor. |
| **In a `static { ... }` block** | Yes | The field must be declared blank (`static final int X;`) and assigned once across static initialization. |
| **In a constructor or instance `{ ... }` block** | No | **Compiler Error:** `cannot assign a value to static final variable` |
| **Never assigned** | No | **Compiler Error:** `variable might not have been initialized` |

* **Blank `static final` fields:** A `static final` field declared without an initializer must be assigned exactly once in static initialization; otherwise it triggers a compiler error.
* **Reassignment trap:** Assigning a `static final` field both at declaration and again in a `static { ... }` block causes a **Compiler Error** (`cannot assign a value to final variable`).
* **`final` static reference trap:** Marking a static reference field `final` prevents reassigning the reference, but does not prevent mutating the referenced object's contents.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Box(int w)` calls `this(w, 10);`; `Box(int w, int h)` assigns both `final` fields | **Valid Output** | Each `final` field is assigned exactly once along the chained path. |
| `final` field assigned at declaration or in `{ ... }` and left untouched in constructors | **Valid Output** | Assigned once before constructor body executes. |
| `final List<String> items = new ArrayList<>(); items.add("A");` | **Valid Output** | Mutating object contents does not reassign the `final` reference. |
| `this(...)` placed after any executable statement | **Compiler Error** | `call to this must be first statement in constructor`. |
| Both `this(...)` and `super(...)` in the same constructor | **Compiler Error** | Only one explicit constructor invocation is allowed as the first statement. |
| Calling constructor by class name (e.g., `Hamster(weight);`) | **Compiler Error** | Must use `this(weight);` instead. |
| Direct or indirect recursive `this(...)` cycle | **Compiler Error** | `recursive constructor invocation`. |
| Assigning a `final` field in both `{ ... }` and a constructor | **Compiler Error** | `variable might already have been assigned`. |
| Assigning a `final` field in both Constructor A (which calls `this(...)`) and Constructor B | **Compiler Error** | `variable might already have been assigned`. |
| Leaving a `final` field unassigned in any non-delegating constructor | **Compiler Error** | `variable might not have been initialized`. |
| Reassigning a `final` reference field after initialization | **Compiler Error** | Cannot assign a value to a `final` variable. |
| Calling a method on a `final` reference field initialized to `null` | **Runtime Exception** | Compiles cleanly; throws `NullPointerException` at runtime. |
| Blank `static final int X;` assigned once in a `static { ... }` block | **Valid Output** | Assigned exactly once during static initialization. |
| `static final int X;` never assigned | **Compiler Error** | `variable X might not have been initialized` |
| `static final int X = 1;` reassigned in `static { X = 2; }` | **Compiler Error** | `cannot assign a value to final variable X` |
| Blank `static final int X;` assigned in a constructor | **Compiler Error** | `cannot assign a value to static final variable X` |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Valid Constructor Chaining with `this()` and `final` Fields
```java
public class Box {
    private final int width;
    private final int height;

    public Box(int width) {
        this(width, 10);
    }

    public Box(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public static void main(String[] args) {
        Box box = new Box(5);
        System.out.println(box.width + "x" + box.height); // 5x10
    }
}
```

#### 2. Valid `final` Field Initialization Locations & Reference Mutation
```java
import java.util.ArrayList;
import java.util.List;

public class FinalFieldLocations {
    private final String label = "Java 21";
    private final int capacity;
    private final List<String> tags = new ArrayList<>();

    {
        capacity = 100;
    }

    public FinalFieldLocations(String initialTag) {
        tags.add(initialTag); // Valid: mutates object state, does not reassign reference
    }

    public static void main(String[] args) {
        FinalFieldLocations demo = new FinalFieldLocations("OCP");
        System.out.println(demo.label + " | " + demo.capacity + " | " + demo.tags);
    }
}
```

#### 3. Valid `final` Static Field Initialization
```java
public class StaticFinalInitialization {
    private static final int LIMIT;
    private static final String NAME = "OCP";

    static {
        LIMIT = 10;
    }

    public static void main(String[] args) {
        System.out.println(NAME + ":" + LIMIT); // OCP:10
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### 1. `this()` Placement, `super()` Conflict & Class-Name Invocation Traps
```java
public class ConstructorChainingTraps {
    private int weight;

    public ConstructorChainingTraps() {
        // ConstructorChainingTraps(10); // DOES NOT COMPILE: cannot invoke constructor by class name
        // System.out.println("start");
        // this(10);                     // DOES NOT COMPILE: call to this must be first statement in constructor
        // super();
        // this(10);                     // DOES NOT COMPILE: cannot call both super() and this()
    }

    public ConstructorChainingTraps(int weight) {
        this.weight = weight;
    }
}
```

#### 2. Recursive Constructor Cycle Trap
```java
public class RecursiveCycleTrap {
    public RecursiveCycleTrap() {
        // this(1); // DOES NOT COMPILE: recursive constructor invocation
    }

    public RecursiveCycleTrap(int value) {
        // this();  // DOES NOT COMPILE: recursive constructor invocation
    }
}
```

#### 3. Duplicate Assignment & Unassigned `final` Field Traps
```java
public class MouseHouse {
    private final int volume;
    private final String type;
    private final String missing; // DOES NOT COMPILE if left unassigned by any non-delegating constructor

    {
        volume = 10;
    }

    public MouseHouse(String type) {
        this.type = type;
        this.missing = "Assigned";
    }

    public MouseHouse() {
        // volume = 20;     // DOES NOT COMPILE: variable volume might already have been assigned
        // this("Default"); // DOES NOT COMPILE if preceded by volume = 20;
        this("Default");
        // this.type = "X"; // DOES NOT COMPILE: variable type might already have been assigned
    }
}
```

#### 4. `static final` Assignment Traps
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

    public static void main(String[] args) {
        System.out.println(mutableStatic + " " + deferredFinal + " " + inlineFinal); // 1 2 3
    }
}
```

#### 5. Runtime Trap: `final` Reference Initialized to `null`
```java
public class FinalNullRuntimeTrap {
    private final String text = null;

    public void printLength() {
        System.out.println(text.length()); // Compiles; throws NullPointerException at runtime
    }

    public static void main(String[] args) {
        new FinalNullRuntimeTrap().printLength();
    }
}
```