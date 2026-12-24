# Unary & Binary Arithmetic Operators (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Operator Flavors
Java supports three flavors of operators applied to one, two, or three operands, respectively:
* **Unary operators:** Act on exactly one operand.
* **Binary operators:** Act on two operands.
* **Ternary operators:** Act on three operands (covered in a separate lesson).

---

### B. Unary Operators & Increment/Decrement
Mismatched operand types produce a **compiler error**, never a runtime exception.

| Operator | Name | Valid Operand Types | Effect / Promotion Rule |
| :--- | :--- | :--- | :--- |
| `!` | Logical complement | `boolean` | Flips `true` to `false` and `false` to `true` |
| `~` | Bitwise complement | `byte`, `short`, `char`, `int`, `long` | Inverts every bit; mathematically equals `-(x + 1)` |
| `+` | Unary plus | Numeric primitives | Indicates positive value; promotes `byte`/`short`/`char` to `int` |
| `-` | Negation | Numeric primitives | Reverses numeric sign; promotes `byte`/`short`/`char` to `int` |
| `++x` | Pre-increment | Numeric variables | Increments by 1 first, then evaluates to the new value |
| `--x` | Pre-decrement | Numeric variables | Decrements by 1 first, then evaluates to the new value |
| `x++` | Post-increment | Numeric variables | Evaluates to the original value first, then increments by 1 |
| `x--` | Post-decrement | Numeric variables | Evaluates to the original value first, then decrements by 1 |

**Key Unary Exam Traps:**
* **Type mismatches do not compile:** `!5`, `~true`, and `-false` are all **compiler errors**.
* **Variables vs. literals:** `++` and `--` require a **variable**, never a literal or arbitrary expression (e.g., `++5` is a **compiler error**).
* **Double signs vs. decrement:** `-(-x)` and `- -x` negate twice, whereas `--x` is pre-decrement.
* **Unary numeric promotion:** Applying `+`, `-`, or `~` to a `byte`, `short`, or `char` yields an `int`. Assigning that result back to a smaller type without a cast fails to compile.
* **Implicit cast on `++` / `--`:** Unlike `+`, `-`, and `~`, the `++` and `--` operators include an **implicit cast** back to the variable's original type.

---

### C. Binary Arithmetic Operators
Act on two operands: addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), and modulus (`%`).

* **Integer division truncates toward zero:** Fractional parts are dropped, not rounded (`11 / 3` is `3`; `-11 / 3` is `-3`).
* **Modulus sign rule:** `a % b` returns the remainder after division, keeping the sign of the **left operand (dividend)**:
  * `-11 % 3` evaluates to `-2`
  * `11 % -3` evaluates to `2`
* **Zero divisor behavior (Compiler vs. Runtime):**
  * Integer `/` or `%` by `0` **compiles cleanly** and throws **`ArithmeticException` at runtime**.
  * Floating-point `/` or `%` by `0.0` **never throws**—it evaluates to `Infinity`, `-Infinity`, or `NaN`.
* **Binary numeric promotion:** Combining `byte`, `short`, or `char` values with any binary arithmetic operator automatically promotes them to `int`. Assigning the result to a `byte`, `short`, or `char` without an explicit cast causes a **compiler error** (e.g., `short sum = a + b;`).

---

### D. Operator Precedence & Evaluation Order
**Precedence** controls how operands are grouped (parentheses always override defaults).

| Priority | Operators | Category | Associativity / Order |
| :--- | :--- | :--- | :--- |
| 1 (Highest) | `x++`, `x--` | Post-unary | Left to right |
| 2 | `++x`, `--x` | Pre-unary | Left to right |
| 3 | `-`, `+`, `!`, `~` | Other unary | Right to left |
| 4 | `*`, `/`, `%` | Multiplicative | Left to right |
| 5 | `+`, `-` | Additive | Left to right |
| 6 (Lowest) | `=` | Assignment | Right to left |

* **Critical 1Z0-830 distinction:** **Precedence controls grouping, while operand evaluation runs strictly left to right.**
  * In `a + ++a`, Java reads the left `a` *before* executing `++a` on the right, even though `++` has higher precedence than `+`.
* In expressions like `-total / 3`, unary negation `-` binds tighter than `/`, so `-total` is evaluated before dividing by `3`.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `!false` | **Valid output:** `true` | Logical complement applied to `boolean` |
| `~5` | **Valid output:** `-6` | Bitwise complement formula: `-(5 + 1)` |
| `-11 / 3` | **Valid output:** `-3` | Integer division truncates toward zero |
| `-11 % 3` / `11 % -3` | **Valid output:** `-2` / `2` | Remainder keeps the sign of the left operand |
| `int lion = 3; int tiger = ++lion * 5 / lion--;` | **Valid output:** `lion=3`, `tiger=5` | `((++lion) * 5) / (lion--)` $\rightarrow$ `(4 * 5) / 4` |
| `10.0 / 0.0` / `0.0 / 0.0` | **Valid output:** `Infinity` / `NaN` | Floating-point division by zero never throws |
| `byte b = 1; b++;` | **Valid** | `++` includes an implicit cast back to `byte` |
| `!5`, `~true`, `-false` | **Compiler Error** | Invalid operand type for unary operator |
| `++5` | **Compiler Error** | Increment/decrement requires a variable, not a literal |
| `short a = 1, b = 2; short c = a + b;` | **Compiler Error** | Binary arithmetic promotes `short` operands to `int` |
| `short a = 1; short b = -a;` | **Compiler Error** | Unary `-` promotes `short` to `int` |
| `int x = 10 / 0;` or `int y = 10 % 0;` | **Runtime Exception** | Compiles cleanly; throws `ArithmeticException` at runtime |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

```java
public class UnaryAndBinaryCore {
    public static void main(String[] args) {
        // 1. Unary operators
        boolean isLocked = false;
        int count = 5;
        System.out.println(!isLocked);  // true
        System.out.println(~count);     // -6  (bitwise complement: -(5 + 1))
        System.out.println(+count);     // 5
        System.out.println(-count);     // -5

        // 2. Pre- and post-increment/decrement with precedence
        int lion = 3;
        int tiger = ++lion * 5 / lion--; // ((4) * 5) / (4) -> 5; lion ends at 3
        System.out.println("lion is " + lion);   // lion is 3
        System.out.println("tiger is " + tiger); // tiger is 5

        // 3. Combining negation, multiplicative precedence, division, and modulus
        int total = 2 * 5 + 3 * 4 - 8;           // 10 + 12 - 8 = 14
        int adjusted = -total / 3 + 11 % 4;      // -4 + 3 = -1 (integer division truncates)
        System.out.println(!isLocked + " | " + total + " | " + adjusted); // true | 14 | -1

        // 4. Integer division truncation and modulus sign rule
        System.out.println(11 / 3);    // 3
        System.out.println(-11 / 3);   // -3 (truncated toward zero, not -4)
        System.out.println(-11 % 3);   // -2 (keeps sign of left operand)
        System.out.println(11 % -3);   // 2  (keeps sign of left operand)
    }
}
```

### B. Edge Cases & Subtle Mechanics

```java
public class OperatorEdgeCases {
    public static void main(String[] args) {
        // 1. Left-to-right operand evaluation beats precedence for side effects
        int a = 5;
        int result = a + ++a; // Left 'a' is read as 5 before right '++a' increments to 6
        System.out.println("result=" + result + ", a=" + a); // result=11, a=6

        // 2. Double negation vs. pre-decrement
        int value = 4;
        System.out.println(-(-value)); // 4
        System.out.println(- -value);  // 4
        System.out.println(--value);   // 3

        // 3. Implicit cast on ++ and -- for smaller numeric types
        byte smallByte = 10;
        smallByte++;                   // Compiles: implicit cast back to byte
        System.out.println(smallByte); // 11

        // 4. Floating-point division and modulus by zero never throw
        System.out.println(10.0 / 0.0);  // Infinity
        System.out.println(-10.0 / 0.0); // -Infinity
        System.out.println(0.0 / 0.0);   // NaN
        System.out.println(10.0 % 0.0);  // NaN
    }
}
```

### C. Compiler Errors & Runtime Traps

```java
public class OperatorTraps {
    public static void main(String[] args) {
        // --- Unary type mismatches ---
        // boolean invalidNot = !5;           // DOES NOT COMPILE: '!' requires boolean
        // int invalidComplement = ~true;     // DOES NOT COMPILE: '~' requires integer primitive
        // boolean invalidNegate = -false;    // DOES NOT COMPILE: '-' requires numeric primitive

        // --- Increment/decrement on non-variables ---
        // int literalInc = ++5;              // DOES NOT COMPILE: '++' requires a variable, not a literal

        // --- Numeric promotion traps ---
        short first = 2;
        short second = 3;
        // short negated = -first;            // DOES NOT COMPILE: unary '-' promotes short to int
        // short sum = first + second;        // DOES NOT COMPILE: binary '+' promotes short to int
        int promotedSum = first + second;     // Valid: stored in int
        System.out.println(promotedSum);

        // --- Runtime exceptions (compile cleanly) ---
        try {
            int divideByZero = 10 / 0;        // Throws ArithmeticException at runtime
            System.out.println(divideByZero);
        } catch (ArithmeticException e) {
            System.out.println("Caught division by zero: " + e.getClass().getSimpleName());
        }

        try {
            int modByZero = 10 % 0;           // Throws ArithmeticException at runtime
            System.out.println(modByZero);
        } catch (ArithmeticException e) {
            System.out.println("Caught modulus by zero: " + e.getClass().getSimpleName());
        }
    }
}
```