# Variables, Scope & Local Variable Type Inference (`variables_scope_and_local_variable_type_inference.md`)

**OCP Java SE 21 Developer (1Z0-830)** | Chapter 1: Building Blocks

---

## 1. Core Concepts & Exam Rules

### A. Variable Categories & Scope Boundaries

| Variable Type | Where Declared | Lifetime & Scope | Default Value |
| :--- | :--- | :--- | :--- |
| **Local variable** | Inside a method, constructor, or initializer block | Exists from declaration until the enclosing `{ }` block ends | **None** (must be explicitly initialized before reading) |
| **Instance variable (field)** | Directly inside a class body (non-`static`) | Exists for the lifetime of the object; accessible throughout the class | `0` (numeric), `0.0` (floating-point), `false` (`boolean`), `null` (reference) |
| **Class variable (`static` field)** | Directly inside a class body with `static` | Exists from class loading until the program ends; shared across all instances | `0` (numeric), `0.0` (floating-point), `false` (`boolean`), `null` (reference) |

* **Local variable initialization rule:** Uninitialized local variables do not receive default values. Reading a local variable before it is guaranteed to be assigned on every code path triggers a **compiler error** (`variable might not have been initialized`).
* **Post-declaration initialization:** Declaring a local variable without a value and assigning it on a later line *before* reading it is **valid** (e.g., `int x; x = 3; return x;`).
* **Block scope rule:** A local variable declared inside an `if` block, loop, or initializer block goes out of scope the moment its closing brace `}` is reached. Accessing it after that brace triggers a **compiler error** (`cannot find symbol`).
* **Nested blocks:** An inner block (e.g., an `if` inside a method, or a `while` inside an `if`) can read variables declared in enclosing outer blocks, but outer blocks cannot read variables declared inside inner blocks.

### B. Multiple Variable Declarations

* **Same type only:** You may declare (and optionally initialize) multiple variables in a single statement only when they share the exact same type:
  * Valid: `int a = 1, b = 2;` or `int a, b = 3;`
  * Invalid: `int num, String value;` -> **Compiler Error** (cannot mix types in one declaration statement).
* **Per-variable initialization:** In `int a, b = 3;`, only `b` is initialized; `a` remains uninitialized until assigned.

### C. Local Variable Type Inference (`var`)

* **Compile-time inference:** `var` lets the compiler deduce a local variable's type from its initializer expression. It is **not** dynamic typing—once inferred, the variable's type is fixed.
* **Local variables only:** `var` may be used **only** for local variables inside methods, constructors, or initializer blocks.
  * Invalid for instance fields, class (`static`) fields, or method parameters -> **Compiler Error**.
* **Same-statement initialization required:** The compiler must be able to infer the type on the declaration line itself.
  * Invalid: `var x; x = 1;` -> **Compiler Error** (cannot use `var` without an initializer).
* **No `var` with uninitialized or ambiguous targets:** Leaving a `var` declaration uninitialized always fails compilation.

### D. Identifier Rules (Applies to Explicit Types & `var`)

* **Allowed characters:** Letters, digits, currency symbols (`$`, etc.), and underscores (`_`).
* **Cannot start with a digit:** e.g., `3dmap` -> **Compiler Error**.
* **Cannot be a single underscore (`_`):** Since Java 9+, `_` alone is disallowed as an identifier -> **Compiler Error**.
* **Cannot be a reserved word:** e.g., `this`, `true`, `class`, `int` -> **Compiler Error**.

---

## 2. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Reading an instance or `static` field without explicit initialization | **Valid output** | Prints default value (`0`, `0.0`, `false`, or `null`) |
| Reading a local variable before assignment | **Compiler Error** | `variable might not have been initialized` |
| Reading a local variable assigned on a later line before use | **Valid output** | Compiler verifies definite assignment before read |
| Accessing a local variable declared in an `if`/loop block after its `}` | **Compiler Error** | `cannot find symbol` (out of scope) |
| Declaring `int num, String value;` in one statement | **Compiler Error** | Multiple variables in one statement must share a type |
| `var count = 5;` inside a method/constructor/initializer block | **Valid output** | Compiler infers `int` |
| `var x;` followed by `x = 1;` on the next line | **Compiler Error** | `var` requires an initializer on the same statement |
| Using `var` for an instance field, `static` field, or method parameter | **Compiler Error** | `var` is restricted to local variables |
| Naming a variable `3dmap`, `_`, or `this` | **Compiler Error** | Illegal identifier syntax / reserved word |
| Calling a method on a `null` reference field (e.g., default `String` field) | **Runtime Exception** | `NullPointerException` |

---

## 3. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Scope Boundaries & Default Values

```java
public class ScopeCheck {
    static int classCount = 1;
    static String defaultStaticLabel; // Defaults to null
    private String label = "Java 21";
    private int defaultInstanceCount; // Defaults to 0

    public void check(boolean flag) {
        int methodLocal = 10;
        int deferredInit;
        deferredInit = 3; // Valid: initialized before read

        if (flag) {
            int blockLocal = 20;
            System.out.println(classCount + " " + label + " " + methodLocal + " " + blockLocal);
        }

        System.out.println(deferredInit + defaultInstanceCount);
        System.out.println(defaultStaticLabel);
    }

    public static void main(String[] args) {
        new ScopeCheck().check(true);
    }
}
```

### B. Core Working Syntax: Nested Block Scope & `var`

```java
public class LocalVarAndScope {
    public void eatMore(boolean hungry, int amountOfFood) {
        int roomInBelly = 5;
        if (hungry) {
            var timeToEat = true; // Inferred as boolean
            while (amountOfFood > 0) {
                int amountEaten = 2;
                roomInBelly = roomInBelly - amountEaten;
                amountOfFood = amountOfFood - amountEaten;
            }
            System.out.println(timeToEat + " " + roomInBelly);
        }
    }

    public static void main(String[] args) {
        var count = 5;            // Inferred as int
        var greeting = "Hello";   // Inferred as String
        int a = 1, b = 2;         // Valid: same type
        System.out.println(count + " " + greeting + " " + (a + b));
    }
}
```

### C. Edge Cases & Compiler/Runtime Traps

```java
public class VariableTraps {
    // var instanceField = 10;      // DOES NOT COMPILE: 'var' is not allowed here (instance field)
    // static var staticField = 10; // DOES NOT COMPILE: 'var' is not allowed here (class field)
    private String uninitializedRef; // Defaults to null

    // public void badParam(var x) {} // DOES NOT COMPILE: 'var' is not allowed here (method parameter)

    public int uninitializedLocal() {
        int y = 10;
        int x;
        // int reply = x + y; // DOES NOT COMPILE: variable x might not have been initialized
        return y;
    }

    public void scopeTrap(boolean flag) {
        if (flag) {
            var teenyBit = true;
            System.out.println(teenyBit);
        }
        // System.out.println(teenyBit); // DOES NOT COMPILE: cannot find symbol (out of scope)
    }

    public void declarationAndVarTraps() {
        // int num, String value; // DOES NOT COMPILE: different types in one declaration statement

        // var message;           // DOES NOT COMPILE: cannot use 'var' on variable without initializer
        // message = "Hello";

        // int 3dmap = 1;         // DOES NOT COMPILE: identifier cannot start with a digit
        // int _ = 2;             // DOES NOT COMPILE: underscore '_' is a keyword in Java 9+
        // int this = 3;          // DOES NOT COMPILE: 'this' is a reserved word
    }

    public void runtimeNullTrap() {
        System.out.println(uninitializedRef.length()); // Compiles; throws NullPointerException at runtime
    }
}
```