# Varargs Parameters (OCP Java SE 21 | 1Z0-830)
**Chapter 5: Methods** | Scope: Structural rules for declaring varargs parameters in method signatures, valid vs. invalid placement/multiplicity, array equivalence, and compile-time traps.

---

## 1. Core Concepts & Exam Rules

### A. Syntax & Underlying Mechanic
* **Declaration syntax:** Append an ellipsis (`...`) immediately after the parameter type (e.g., `String... names` or `int... steps`).
* **Purpose:** Allows a method to accept **zero or more** arguments of the specified type without requiring callers to manually construct an array.
* **Internal representation:** Inside the method body, Java treats a varargs parameter as a standard **array** of that type (e.g., `int... steps` behaves like `int[] steps`).

### B. The Two Structural Rules of Varargs (Checked at Compile Time)
To ensure the compiler can unambiguously map incoming arguments to parameters, every method signature using varargs must obey both rules:

1. **At most one varargs parameter per method:** A method signature cannot declare two or more varargs parameters, **even if their types are completely different** (e.g., `String... names, int... ages` is illegal).
2. **Must be the last parameter:** If a method combines regular parameters with a varargs parameter, the varargs parameter must appear at the **very end** of the parameter list.

* **Key Exam Trap:** Both rules are enforced strictly at **compile time**. Violating either rule produces a **compiler error** before the method body is ever evaluated.
* **Workaround for multiple lists:** To accept multiple variable-length sequences in one signature, change all earlier ones to standard array parameters (e.g., `String[] names, int... ages`).

### C. Valid vs. Invalid Method Declarations Matrix
| Method Declaration | Outcome | Exact Reason / Rule |
| :--- | :--- | :--- |
| `public void walk(int... steps)` | **Valid** | Single varargs parameter in the final (only) position |
| `public void walk(int start, int... steps)` | **Valid** | Regular parameter first; single varargs parameter last |
| `public void log(String level, boolean flag, int... codes)` | **Valid** | Multiple regular parameters first; single varargs parameter last |
| `public void combine(String[] names, int... ages)` | **Valid** | First list is a standard array; only one varargs parameter in the final position |
| `public void walk(int... steps, int start)` | **Compiler Error** | Violates Rule 2: varargs parameter must be the last parameter |
| `public void log(String level, int... codes, boolean flag)` | **Compiler Error** | Violates Rule 2: `boolean flag` follows `int... codes` |
| `public void walk(int... steps, int... more)` | **Compiler Error** | Violates Rule 1: more than one varargs parameter declared |
| `public void combine(String... names, int... ages)` | **Compiler Error** | Violates Rule 1: multiple varargs disallowed even when types differ |

---

## 2. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Single varargs parameter at the end of a parameter list | **Valid** | Satisfies both structural rules |
| Regular parameter(s) + single varargs parameter last | **Valid** | Satisfies both structural rules |
| Standard array parameter(s) + single varargs parameter last | **Valid** | Array (`[]`) does not count toward the one-varargs limit |
| Any parameter placed after a varargs parameter | **Compiler Error** | Varargs parameter must be the last parameter in the list |
| Two or more varargs parameters (same or different types) | **Compiler Error** | At most one varargs parameter is allowed per method signature |

---

## 3. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Valid Varargs Declarations
```java
public class VarargsValidSignatures {
    public void walk(int... steps) {
        System.out.println("Steps count: " + steps.length);
    }

    public void walk(int start, int... steps) {
        System.out.println("Start: " + start + ", remaining steps: " + steps.length);
    }

    public void log(String level, boolean flag, int... codes) {
        System.out.println(level + " | flag=" + flag + " | codes=" + codes.length);
    }

    public void combine(String[] names, int... ages) {
        // Array parameter does not violate the single-varargs limit
        System.out.println("Names: " + names.length + ", ages: " + ages.length);
    }
}
```

### B. Edge Cases & Compiler Traps: Invalid Varargs Declarations
```java
public class VarargsInvalidSignatures {
    // DOES NOT COMPILE: varargs parameter must be the last parameter
    // public void walk(int... steps, int start) {}

    // DOES NOT COMPILE: varargs parameter must be the last parameter (boolean flag follows it)
    // public void log(String level, int... codes, boolean flag) {}

    // DOES NOT COMPILE: more than one varargs parameter declared
    // public void walk(int... steps, int... more) {}

    // DOES NOT COMPILE: multiple varargs disallowed even with different types (String vs. int)
    // public void combine(String... names, int... ages) {}
}
```