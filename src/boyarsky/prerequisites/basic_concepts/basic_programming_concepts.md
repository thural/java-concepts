# Basic Programming Concepts (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Classes, Fields, Methods & Objects
* **Class:** Fundamental building block of a Java program; acts as the blueprint for objects.
* **Primary class members:**
  * **Fields (variables):** Store program/object state.
  * **Methods:** Functions/procedures that operate on state and execute instructions when invoked with arguments.
* **Object:** Runtime instance of a class allocated in memory (typically via `new`).
* **Reference variable:** Stores a reference (memory address) pointing to an object.
* **Entry point:** Java programs begin execution at `main()` (typically `public static void main(String[] args)`).
  * Command-line arguments are zero-indexed starting at `args[0]`.
  * Accessing an argument index that was not passed throws `ArrayIndexOutOfBoundsException` at **runtime**.

---

### B. Variables & Data Types
A variable is a named storage location holding data of a specific type.

| Category | What It Stores | Examples |
| :--- | :--- | :--- |
| **Primitive types** | Actual value stored directly in memory | `int`, `double`, `boolean` |
| **Reference types** | Reference (memory address) pointing to an object | `String`, custom classes (e.g., `Egg`, `Counter`), wrapper classes (e.g., `Integer`) |

* **Declaration & Initialization:**
  * Variables must be **declared** (given a type and name) and **initialized** (assigned a value) before use.
  * **Multiple variables in one statement:** Valid **only** when all variables share the same type (e.g., `int a = 1, b = 2;`). Mixing types in one statement (e.g., `int num, String value;`) is a **compiler error**.
* **Local variable type inference (`var`):**
  * Compiler infers the type from the initializer expression.
  * Scoped strictly to **local variables**.
* **Identifiers:**
  * May contain letters, digits, currency symbols, or underscores (`_`).
  * Cannot begin with a digit (e.g., `3dmap` -> **compiler error**).
  * Cannot be a reserved keyword (e.g., `this` -> **compiler error**).
  * Cannot be a single underscore character (`_`).
* **Numeric literals with underscores:**
  * Allowed **only** between two digits (e.g., `1_000`).
  * Disallowed at the start, end, or adjacent to a decimal point (e.g., `_100_.0_` -> **compiler error**).

---

### C. Variable Scope & Default Values
| Variable Kind | Where It Exists (Lifetime / Scope) | Initialization Requirement |
| :--- | :--- | :--- |
| **Instance variable (field)** | Exists for the lifetime of the object; accessible throughout the class | Receives a default value if not explicitly initialized |
| **Local variable** | Exists only inside the block or method `{ ... }` where declared | Requires **explicit initialization** before reading |

* **Scope trap:** Referencing a local variable outside its declaring method or `{ ... }` block causes a **compiler error**.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason |
| :--- | :--- | :--- |
| `Counter c = new Counter(); c.add(4); System.out.println(c.count);` (`count` starts at `1`) | **Valid output:** `5` | `c.add(4)` updates object field `count` from `1` to `5`. |
| Accessing a local variable declared in `printLabel()` from inside `main()` | **Compiler Error** | Local variable is out of scope outside its declaring block/method. |
| `int num, String value;` | **Compiler Error** | Cannot declare multiple variables of different types in one statement. |
| Identifier named `3dmap`, `this`, or `_` | **Compiler Error** | Invalid identifier (starts with digit, reserved keyword, or single `_`). |
| Numeric literal `_100_.0_` | **Compiler Error** | Underscore must appear only between two digits. |
| Reading an uninitialized local variable | **Compiler Error** | Local variables do not receive default values. |
| `java Zoo Zoo` when `main()` reads `args[1]` | **Runtime Exception** | Throws `ArrayIndexOutOfBoundsException` (only `args[0]` exists). |
| Reading a field or calling a method on a `null` reference | **Runtime Exception** | Throws `NullPointerException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Tracing State with Fields and Methods
```java
public class Counter {
    private int count = 1;

    public void add(int amount) {
        count = count + amount;
    }

    public static void main(String[] args) {
        Counter counter = new Counter();
        counter.add(4);
        System.out.println(counter.count); // 5
    }
}
```

#### 2. Instance vs. Local Variable Scope
```java
public class ScopeCheck {
    private String label = "Java 21";

    public void printLabel() {
        int version = 21;
        System.out.println(label + " - " + version); // Java 21 - 21
    }

    public static void main(String[] args) {
        ScopeCheck check = new ScopeCheck();
        check.printLabel();
    }
}
```

#### 3. Local Variable Type Inference, Identifiers & Underscores
```java
public class VariableBasics {
    public static void main(String[] args) {
        var count = 1_000;
        int first = 1, second = 2;
        String greeting = "OCP";
        System.out.println(count + " " + first + " " + second + " " + greeting);
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

```java
public class BasicConceptTraps {
    private String classLabel = "Java 21";

    public void defineLocal() {
        int localVersion = 21;
        System.out.println(classLabel + " " + localVersion);
    }

    public static void main(String[] args) {
        BasicConceptTraps traps = new BasicConceptTraps();
        traps.defineLocal();

        // System.out.println(localVersion); // DOES NOT COMPILE: localVersion is out of scope in main()

        // int num, String value; // DOES NOT COMPILE: different types in a single declaration statement

        // int 3dmap = 1; // DOES NOT COMPILE: identifier cannot begin with a digit
        // int this = 2;  // DOES NOT COMPILE: reserved keyword cannot be used as an identifier
        // int _ = 3;     // DOES NOT COMPILE: single underscore is not a valid identifier

        // double invalidLiteral = _100_.0_; // DOES NOT COMPILE: underscores allowed only between digits

        int uninitialized;
        // System.out.println(uninitialized); // DOES NOT COMPILE: local variable must be initialized before use

        // If invoked with fewer than 2 arguments (e.g., java BasicConceptTraps Zoo):
        System.out.println(args[1]); // Throws ArrayIndexOutOfBoundsException at runtime
    }
}
```