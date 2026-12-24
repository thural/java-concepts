# Decision Making with `if/else` (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Syntax Requirements for `if`, `else if`, and `else`
* **Required parentheses:** The conditional expression must always be enclosed in `(...)` (e.g., `if (hour < 12)`). Omitting parentheses causes a **compiler error**.
* **Strict `boolean` condition:** Java does **not** treat `0`, `1`, or object references as booleans. The condition inside `if (...)` must evaluate strictly to primitive `boolean` or an unboxed `Boolean` wrapper.
* **Assignment (`=`) vs. equality (`==`) trap:**
  * `if (x = 5)` -> **Compiler Error** (assignment evaluates to `int`, not `boolean`).
  * `if (flag = true)` -> **Compiles & Runs** (assignment evaluates to `boolean`; assigns `true` to `flag` and always enters the branch).
* **Optional `else` and `else if`:**
  * `if` can stand alone, pair with a single `else`, or chain with one or more `else if` branches.
  * Evaluation proceeds strictly **top to bottom**; **at most one** branch executes—the first whose condition evaluates to `true`. All remaining branches in the chain are skipped.
* **Orphan `else`:** An `else` clause without a preceding unmatched `if` causes a **compiler error**.

---

### B. Curly Brace Rules, Block vs. Single Statements, & Scoping
| Rule / Construct | Behavior | Outcome |
| :--- | :--- | :--- |
| **Braced block `{ ... }`** | Groups zero or more statements into a single compound statement. | All statements inside `{}` belong to that branch. |
| **Braceless branch** | Omits `{}` after `if (...)`, `else if (...)`, or `else`. | Binds **only the very next single statement**. |
| **Misleading indentation** | Second line indented under a braceless `if` / `else if` / `else`. | Compiler ignores whitespace; second line executes **unconditionally**. |
| **Empty semicolon trap** | `if (condition);` followed by a statement or `{ ... }` block. | The `;` is an empty statement acting as the entire `if` body; what follows runs **unconditionally**. |
| **Dangling `else`** | Nested braceless `if` statements followed by `else`. | `else` always pairs with the **nearest preceding unmatched `if`**, regardless of indentation. |
| **Block scope** | Local variable declared inside `{ ... }`. | In scope only until that block's closing `}`. Accessing it outside causes a **compiler error**. |
| **Standalone local declaration** | `if (ok) int x = 1;` (no braces). | **Compiler Error** (local variable declarations are only valid inside a block `{ ... }`). |

---

### C. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario / Code Pattern | Outcome | Exact Reason |
| :--- | :--- | :--- |
| `if (hour < 12) System.out.println("AM");` | **Valid Output** | Parentheses present; condition evaluates to `boolean`. |
| `if hour < 12 {}` | **Compiler Error** | Missing required parentheses around condition. |
| `if (1) {}` or `if (x = 5) {}` | **Compiler Error** | Condition must be `boolean` (or unboxed `Boolean`), not `int`. |
| `if (flag = true) {}` | **Valid Output** | Assignment evaluates to `boolean`; mutates `flag` to `true` and enters branch. |
| `if (ok) int x = 1;` | **Compiler Error** | Local variable declaration is not allowed as the single statement of a braceless `if`. |
| `else { System.out.println("Hi"); }` (no preceding `if`) | **Compiler Error** | Unmatched `else` without a preceding `if`. |
| `if (isOpen = true) if (visitors > 10) ... else ...` | **Valid Output** | Dangling `else` pairs with the inner `if (visitors > 10)`. |
| `if (x < 5); { System.out.println("Always"); }` | **Valid Output** | Semicolon terminates `if`; block executes unconditionally. |
| `Boolean flag = null; if (flag) {}` | **Runtime Exception** | Auto-unboxing `null` `Boolean` to primitive `boolean` throws `NullPointerException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
public class IfElseCore {
    public static void main(String[] args) {
        int hourOfDay = 15;

        if (hourOfDay < 11) {
            System.out.println("Good Morning");
        } else if (hourOfDay < 18) {
            System.out.println("Good Afternoon");
        } else {
            System.out.println("Good Evening");
        }

        // Single-statement braceless branch (valid)
        boolean isOpen = true;
        if (isOpen)
            System.out.println("Door is open");
    }
}
```

---

### B. Edge Cases: Indentation, Dangling `else`, Semicolon Trap, & Assignment
```java
public class IfElseEdgeCases {
    public static void main(String[] args) {
        // 1. Misleading indentation on braceless else if
        int hourOfDay = 15;
        int greetingCount = 0;

        if (hourOfDay < 11)
            System.out.println("Good Morning");
        else if (hourOfDay < 18)
            System.out.println("Good Afternoon");
            greetingCount++; // Runs unconditionally despite indentation
        System.out.println("Count: " + greetingCount); // Prints "Count: 1"

        // 2. Boolean assignment + dangling else
        boolean isOpen = false;
        int visitors = 5;

        if (isOpen = true) // Valid: assigns true and evaluates to boolean true
            if (visitors > 10)
                System.out.println("Crowded");
        else // Pairs with nearest unmatched if: if (visitors > 10)
            System.out.println("Closed"); // Prints "Closed"

        // 3. Semicolon immediately after condition
        int count = 10;
        if (count < 5); // Empty statement ends the if
        {
            System.out.println("Runs unconditionally");
        }
    }
}
```

---

### C. Compiler Errors & Runtime Traps
```java
public class IfElseTraps {
    public static void main(String[] args) {
        int value = 5;
        boolean flag = false;

        // if value < 10 {}             // DOES NOT COMPILE: missing parentheses around condition
        // if (value) {}                // DOES NOT COMPILE: int cannot be converted to boolean
        // if (value = 10) {}           // DOES NOT COMPILE: assignment evaluates to int, not boolean
        // if (flag) int localVar = 1;  // DOES NOT COMPILE: variable declaration not allowed without braces

        if (flag) {
            int scopedVar = 42;
            System.out.println(scopedVar);
        }
        // System.out.println(scopedVar); // DOES NOT COMPILE: scopedVar is out of scope outside {}

        // else { System.out.println("Orphan"); } // DOES NOT COMPILE: 'else' without 'if'

        // Runtime trap: unboxing a null Boolean wrapper
        Boolean nullFlag = null;
        if (nullFlag) { // Compiles; throws NullPointerException at runtime
            System.out.println("Unreachable");
        }
    }
}
```