# Enums (`FilterLevel`) — OCP Java SE 21 (1Z0-830)

**Exam Objective:** *Using Object-Oriented Concepts in Java — Create and use enum types with fields, methods, and constructors.* (Chapter 7)

---

## 1. Core Concepts & Exam Rules

### A. Simple vs. Complex Enums

| Feature | Simple Enum | Complex Enum |
| :--- | :--- | :--- |
| **Contents** | Only a comma-separated list of constants | Constants **plus** fields, constructors, concrete methods, or `abstract` methods |
| **Constant list position** | First (only element) | Must **always** appear first in the enum body |
| **Trailing semicolon (`;`)** | **Optional** | **Required** immediately after the constant list |
| **Inheritance (`extends`)** | Not allowed (cannot extend another enum/class or be marked `final`) | Not allowed (cannot extend another enum/class or be marked `final`) |
| **Interfaces (`implements`)** | Allowed | Allowed |

* **Implicit singleton semantics:** Each enum constant is initialized once by the JVM as a fixed compile-time constant, providing type safety over raw `String` or numeric constants.
* **Equality checks:** Both `==` and `.equals()` compare enum constants safely and evaluate to `true` for the same constant.
* **Direct `int` comparison:** Invalid — an enum constant is an object, not an `int` (`FilterLevel.HIGH == 2` is a **compiler error**).

### B. Built-in Enum Methods

| Method | Return Type | Behavior & Traps |
| :--- | :--- | :--- |
| `EnumType.values()` | `EnumType[]` | Returns an array of all enum constants in declaration order. |
| `name()` | `String` | Returns the exact declared identifier (matches `toString()` by default). |
| `ordinal()` | `int` | Returns the zero-based declaration position (`0, 1, 2, ...`). |
| `EnumType.valueOf(String)` | `EnumType` | Looks up an existing constant by exact case-sensitive name. Does **not** create a new instance. Throws `IllegalArgumentException` at **runtime** if case or spelling does not match. |

### C. Constructors & Initialization Timing

* **Implicit `private`:** All enum constructors are implicitly `private` (the `private` keyword is optional).
* **Access modifier trap:** Declaring an enum constructor `public` or `protected` causes a **compiler error**.
* **No `new` keyword:** Constant declarations invoke constructors via parentheses directly (e.g., `LOW(1)`), without `new`.
* **Execution timing (high-frequency exam trap):**
  * On the **very first reference** to *any* constant of an enum, the JVM invokes the constructor **once for every constant** in declaration order—even for constants never explicitly referenced.
  * Subsequent references to any constant reuse the already-initialized singleton instances; the constructor **never runs again** during the lifetime of the JVM.

### D. Fields & Mutability

* **Instance and `static` fields:** Both are permitted in complex enums.
* **Not implicitly `final` (contrast with interfaces & records):**
  * **Interfaces:** fields are implicitly `public static final`.
  * **Records:** component fields are implicitly `private final` (immutable).
  * **Enums:** fields follow normal class rules and are **not** implicitly `final`. Modifying a non-`final` field on an enum constant at runtime **compiles and succeeds** (though `private final` is best practice because constants are shared singletons).
* **Modifying a field never re-runs the constructor:** Reassigning a mutable field simply mutates the existing singleton instance in memory.

### E. Concrete, Default, and `abstract` Methods

* **Concrete methods:** Declared normally on the enum body and inherited by all constants.
* **Per-constant overrides:** Any constant can override a concrete method using a `{ ... }` body attached to the constant declaration. Constants without a body inherit the default concrete implementation.
* **`abstract` methods:** If an enum declares an `abstract` method, **every** constant must provide an implementation inside its `{ ... }` body. Omitting the implementation on even one constant causes a **compiler error**.

### F. Compiler Error vs. Runtime Exception vs. Valid Output

| Scenario | Result |
| :--- | :--- |
| Simple enum without trailing `;` | **Valid** |
| Complex enum (fields/constructors/methods) without trailing `;` after constants | **Compiler error** |
| Enum constructor marked `public` or `protected` | **Compiler error** |
| Enum `abstract` method missing implementation on any constant | **Compiler error** |
| Comparing enum constant directly to `int` (`FilterLevel.HIGH == 2`) | **Compiler error** |
| Extending an enum or marking an enum `final` | **Compiler error** |
| `FilterLevel.valueOf("high")` (case mismatch or unknown name) | **Runtime exception** (`IllegalArgumentException`) |
| Mutating a non-`final` enum field (`FilterLevel.LOW.threshold = 2;`) | **Valid** (mutates singleton; does not re-run constructor) |
| Referencing one enum constant for the first time | **Valid** (initializes *all* constants in declaration order, once) |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### Simple Enum & Built-in Methods

```java
public enum FilterLevel {
    LOW, MEDIUM, HIGH // Semicolon is optional for simple enums
}

class SimpleFilterDemo {
    public static void main(String[] args) {
        for (FilterLevel level : FilterLevel.values()) {
            System.out.println(level.name() + ":" + level.ordinal());
        }

        FilterLevel parsed = FilterLevel.valueOf("HIGH");
        System.out.println(parsed == FilterLevel.HIGH);
        System.out.println(parsed.equals(FilterLevel.HIGH));
    }
}
```

#### Complex Enum with Interface, `final` Field, Private Constructor & Initialization Order

```java
interface FilterPolicy {
    int getThreshold();
}

public enum FilterLevel implements FilterPolicy {
    LOW(1),
    MEDIUM(5),
    HIGH(10); // Required semicolon before fields/constructors/methods

    private final int threshold;
    public static final String DESCRIPTION = "Content filter level";

    private FilterLevel(int threshold) { // 'private' is optional (implicit)
        this.threshold = threshold;
        System.out.print(threshold + "-");
    }

    @Override
    public int getThreshold() {
        return threshold;
    }

    public static void main(String[] args) {
        FilterLevel first = FilterLevel.LOW;   // Initializes LOW, MEDIUM, HIGH once
        FilterLevel second = FilterLevel.HIGH; // Already initialized; constructor does NOT run
        System.out.println("DONE");            // Output: 1-5-10-DONE
    }
}
```

#### Abstract Method Implemented by Every Constant

```java
public enum FilterLevelWithAbstract {
    LOW {
        @Override
        public String getAction() {
            return "Log only";
        }
    },
    MEDIUM {
        @Override
        public String getAction() {
            return "Flag for review";
        }
    },
    HIGH {
        @Override
        public String getAction() {
            return "Block immediately";
        }
    };

    public abstract String getAction();

    public static void main(String[] args) {
        System.out.println(FilterLevelWithAbstract.LOW.getAction());  // Log only
        System.out.println(FilterLevelWithAbstract.HIGH.getAction()); // Block immediately
    }
}
```

#### Concrete Default Method with Selective Override

```java
public enum FilterLevelWithDefault {
    LOW {
        @Override
        public String getAction() {
            return "Log only";
        }
    },
    HIGH {
        @Override
        public String getAction() {
            return "Block immediately";
        }
    },
    MEDIUM; // Uses the default concrete implementation below

    public String getAction() {
        return "Flag for review";
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### Mutable Enum Field (Compiles & Mutates Singleton Without Re-running Constructor)

```java
public enum MutableFilterLevel {
    LOW(1),
    HIGH(10);

    int threshold; // Not implicitly final; mutable state compiles

    MutableFilterLevel(int threshold) {
        this.threshold = threshold;
    }

    public static void main(String[] args) {
        MutableFilterLevel.LOW.threshold = 2; // Updates existing singleton; constructor does NOT re-run
        System.out.println(MutableFilterLevel.LOW.threshold + " " + MutableFilterLevel.LOW.ordinal()); // Output: 2 0
    }
}
```

#### Compiler Error Traps

```java
enum MissingSemicolonTrap {
    LOW(1), MEDIUM(5), HIGH(10) // DOES NOT COMPILE: missing required semicolon before members
    private final int threshold;
    MissingSemicolonTrap(int threshold) {
        this.threshold = threshold;
    }
}

enum PublicConstructorTrap {
    LOW(1);
    private final int threshold;
    public PublicConstructorTrap(int threshold) { // DOES NOT COMPILE: enum constructors cannot be public or protected
        this.threshold = threshold;
    }
}

enum MissingAbstractImplTrap {
    LOW {
        @Override
        public String getAction() {
            return "Log only";
        }
    },
    MEDIUM, // DOES NOT COMPILE: must implement abstract method getAction()
    HIGH;   // DOES NOT COMPILE: must implement abstract method getAction()

    public abstract String getAction();
}

class EnumComparisonTrap {
    void check() {
        // if (FilterLevel.HIGH == 2) {} // DOES NOT COMPILE: incomparable types: FilterLevel and int
    }
}
```

#### Runtime Exception Trap

```java
class EnumValueOfTrap {
    public static void main(String[] args) {
        // Compiles cleanly; throws IllegalArgumentException at runtime due to case mismatch
        FilterLevel invalid = FilterLevel.valueOf("high");
    }
}
```