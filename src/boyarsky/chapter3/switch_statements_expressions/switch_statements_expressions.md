# Switch Statements & Expressions (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Switch Statement vs. Switch Expression Comparison
| Feature | Switch Statement | Switch Expression |
| :--- | :--- | :--- |
| **Returns a value** | No | Yes (can be assigned or returned directly) |
| **Requires exhaustiveness** | No | Yes (must cover all possible target values) |
| **Fall-through with colon (`:`)** | Yes (requires `break` to stop) | Yes (uses `yield` to return value) |
| **Fall-through with arrow (`->`)** | No | No |
| **Trailing `;` after `}`** | Not required | Required when used in an assignment or statement |
| **`default` branch** | Optional | Mandatory for open types (`int`, `String`, etc.); optional for `enum` only if all constants are covered |

### B. Supported Data Types
A `switch` target expression must evaluate to one of the following types:
* **Supported:**
  * `byte`, `short`, `char`, `int`
  * Wrapper classes: `Byte`, `Short`, `Character`, `Integer`
  * `String`
  * `enum` values
  * `var` (only if the inferred type is one of the supported types above)
* **Not supported (Compiler Error):**
  * `boolean`, `long`, `float`, `double`
  * Wrapper classes: `Boolean`, `Long`, `Float`, `Double`

### C. `case` Label Rules & Compile-Time Constants
* **Must be compile-time constants:** Every `case` expression must be a literal, an `enum` constant, or a `final` variable initialized with a compile-time constant expression.
* **Non-constant values cause a compiler error:** Method parameters and non-`final` variables are rejected by the compiler.
* **No duplicates:** Two `case` labels in the same `switch` cannot evaluate to the same value (**Compiler Error**).
* **Combined values:** Multiple values may be combined in a single `case` label separated by commas (e.g., `case 1, 2, 3:` or `case 10, 9 -> "A";`).

### D. Fall-Through, `default`, and `break` (Switch Statements)
* **Evaluation order:** Java always searches for an exact `case` match **before** considering `default`, regardless of where `default` is placed (top, middle, or bottom).
* **Fall-through behavior:** Without a `break;` statement, execution continues sequentially through subsequent `case` and `default` blocks—even if those labels do not match.
* **Empty `case` labels:** Stacking empty labels (e.g., `case 2: case 3:`) causes `case 2` to fall directly into `case 3`.
* **`default` placement:** Optional in a traditional `switch` statement and may appear anywhere inside the `{ ... }` block. It executes only if no `case` matches, or if execution falls through into it from an earlier label.

### E. Arrow Syntax (`->`), `yield`, and Exhaustiveness (Switch Expressions)
* **Arrow syntax (`->`):** Eliminates accidental fall-through; only the single expression or `{ ... }` block to the right of the matching arrow executes.
* **The `yield` keyword:**
  * Required inside a `{ ... }` block in a `switch` expression to produce the returned value (use `yield`, **not** `return`).
  * Must **not** be used on a single-expression arrow branch (e.g., `case 1 -> "A";`).
* **Semicolon requirement:** A trailing `;` is required after the closing `}` when the `switch` expression is part of an assignment or statement.
* **Exhaustiveness:** Every possible value of the target must be handled.
  * For open types (`int`, `String`, etc.), omitting `default` causes a **Compiler Error**.
  * For `enum` types, `default` may be omitted **only** if every enum constant is explicitly covered.

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Switching on `boolean`, `long`, `float`, `double` (or their wrappers) | **Compiler Error** | Unsupported `switch` target type |
| Using a non-`final` variable or method parameter in a `case` label | **Compiler Error** | `case` value must be a compile-time constant |
| Two `case` labels evaluating to the same value | **Compiler Error** | Duplicate `case` label |
| Missing `default` in a `switch` expression over `int` or `String` | **Compiler Error** | `switch` expression must be exhaustive |
| Omitting `yield` inside a `{ ... }` block of a `switch` expression | **Compiler Error** | Block in `switch` expression must yield a value |
| Using `return` instead of `yield` to return a `switch` expression value | **Compiler Error** | `yield` is required inside a `switch` expression block |
| Missing `;` after `}` in a `switch` expression assignment | **Compiler Error** | Statement syntax error |
| `default:` placed at the top when an exact `case` matches below it | **Valid output** | Exact `case` match jumps directly past `default` |
| Omitting `break;` after a matching `case` | **Valid output (Fall-through)** | Continues executing subsequent `case`/`default` blocks until `break;` or `}` |
| Switching on a `null` wrapper or `String` reference | **Runtime Exception** | Throws `NullPointerException` when unboxed/matched |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Traditional Switch Statement with Fall-Through and `default` at Top
```java
public class SwitchStatementTrace {
    public static void main(String[] args) {
        int day = 2;
        switch (day) {
            default:
                System.out.print("D");
            case 1:
                System.out.print("1");
            case 2:
            case 3:
                System.out.print("23");
            case 4:
                System.out.print("4");
                break;
            case 5:
                System.out.print("5");
        }
        // Output: 234 (skips default and case 1, falls through 2 -> 3 -> 4, exits at break)
    }
}
```

#### 2. Switch Expression with Arrow Syntax, Combined Labels, and `yield`
```java
public class SwitchExpressionDemo {
    public static void main(String[] args) {
        int score = 85;
        String result = switch (score / 10) {
            case 10, 9 -> "A";
            case 8 -> {
                System.out.print("Good ");
                yield "B";
            }
            case 7 -> "C";
            default -> "F";
        }; // Trailing semicolon required
        System.out.println(result);
        // Output: Good B
    }
}
```

#### 3. Exhaustive Enum Switch Expression (No `default` Needed)
```java
enum Season { SPRING, SUMMER, FALL, WINTER }

public class EnumSwitchExpression {
    public static void main(String[] args) {
        Season currentSeason = Season.SUMMER;
        String activity = switch (currentSeason) {
            case SPRING -> "Plant flowers";
            case SUMMER -> "Swim";
            case FALL -> "Rake leaves";
            case WINTER -> "Ski";
        };
        System.out.println(activity); // Swim
    }
}
```

### B. Edge Cases, Compiler Errors & Runtime Traps

#### 1. Invalid Types, Non-Constant Cases, and Duplicate Labels
```java
public class SwitchCompileTraps {
    public static void check(int value, int nonFinalParam) {
        final int constantVal = 10;
        long unsupportedLong = 1L;
        boolean unsupportedBool = true;

        // switch (unsupportedLong) {} // DOES NOT COMPILE: long is not a supported switch type
        // switch (unsupportedBool) {} // DOES NOT COMPILE: boolean is not a supported switch type

        switch (value) {
            case constantVal:
                break;
            // case 10:             // DOES NOT COMPILE: duplicate case label
            // case nonFinalParam:  // DOES NOT COMPILE: constant expression required
            default:
                break;
        }
    }
}
```

#### 2. Switch Expression Traps (Exhaustiveness, `yield`, Semicolon)
```java
public class SwitchExpressionTraps {
    public static void main(String[] args) {
        int level = 2;

        // String missingDefault = switch (level) {
        //     case 1 -> "Low";
        //     case 2 -> "High";
        // }; // DOES NOT COMPILE: switch expression does not cover all possible input values

        // String missingYield = switch (level) {
        //     case 1 -> { System.out.println("One"); } // DOES NOT COMPILE: block must yield a value
        //     default -> "Other";
        // };

        // String missingSemicolon = switch (level) {
        //     case 1 -> "Low";
        //     default -> "Other";
        // } // DOES NOT COMPILE: ';' expected

        // Runtime trap: null String or wrapper reference throws NullPointerException
        String nullableInput = null;
        switch (nullableInput) {
            case "A" -> System.out.println("A");
            default -> System.out.println("Default");
        }
    }
}
```