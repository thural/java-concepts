# Understanding Java Operators (OCP Java SE 21 | 1Z0-830)

**Chapter 2: Operators** | Scope: Operator categories, arity, precedence, associativity, and evaluation-order rules.

---

## 1. Core Concepts & Exam Rules

### A. Operator Categories and Arity
* **Arity:** Number of operands an operator takes—unary (1), binary (2), or ternary (3).
* **Operator categories:**
  * **Assignment:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`
  * **Arithmetic:** `+`, `-`, `*`, `/`, `%`
  * **Unary:** `+`, `-`, `++`, `--`, `!`, `~`, cast `(Type)`
  * **Relational/comparison:** `<`, `<=`, `>`, `>=`, `instanceof`
  * **Equality:** `==`, `!=`
  * **Logical:** `&`, `|`, `^`, `&&`, `||`
  * **Bitwise/shift:** `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`
  * **Ternary:** `condition ? expr1 : expr2`
  * **Member/creation:** `.`, `[]`, `::`, `new`, `->` (lambda)

* **Operator overloading is limited:** `+` is the only overloaded operator (numeric addition and `String` concatenation). Java does not allow custom operator overloading.

---

### B. Precedence and Associativity
**Precedence** controls grouping; **associativity** controls equal-precedence grouping.

| Priority | Operators | Associativity |
| :---: | :--- | :--- |
| 1 (highest) | Postfix: `x++`, `x--`, `.`, `[]`, method calls | Left-to-right |
| 2 | Prefix unary: `++x`, `--x`, `+x`, `-x`, `!`, `~`, casts | Right-to-left |
| 3 | Multiplicative: `*`, `/`, `%` | Left-to-right |
| 4 | Additive: `+`, `-` | Left-to-right |
| 5 | Shift: `<<`, `>>`, `>>>` | Left-to-right |
| 6 | Relational: `<`, `<=`, `>`, `>=`, `instanceof` | Left-to-right |
| 7 | Equality: `==`, `!=` | Left-to-right |
| 8 | Bitwise AND: `&` | Left-to-right |
| 9 | Bitwise XOR: `^` | Left-to-right |
| 10 | Bitwise OR: `|` | Left-to-right |
| 11 | Logical AND: `&&` | Left-to-right |
| 12 | Logical OR: `||` | Left-to-right |
| 13 | Ternary: `?:` | Right-to-left |
| 14 (lowest) | Assignment: `=`, compound assignments | Right-to-left |

* **Parentheses override precedence:** Always evaluated first.
* **Evaluation order:** Operands are evaluated **left-to-right**, even when a right-hand operator has higher precedence (e.g., `a + ++a`).
* **Right-associative examples:** `a = b = 3` assigns `3` to `b`, then to `a`; nested ternaries group from the right.
* **Short-circuit vs. eager logical operators:** `&&`/`||` may skip the right operand; `&`/`|` always evaluate both.

---

### C. Common Operator Rules
* **Numeric promotion:** Binary arithmetic on `byte`/`short`/`char` promotes to `int`; mixing types promotes to the wider type.
* **`String` concatenation:** If either `+` operand is a `String`, concatenation occurs; left-to-right evaluation matters.
* **Boolean restrictions:** Arithmetic operators do not accept `boolean`; logical operators do not accept numbers.
* **`instanceof`:** Tests runtime type compatibility; `null instanceof T` is always `false`.
* **No chaining like Python/JavaScript:** Expressions such as `1 < x < 5` compile only if types allow (e.g., boolean/int mismatch → compiler error).

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int x = 2 + 3 * 4;` | **Valid output:** `14` | `*` has higher precedence than `+`. |
| `int x = (2 + 3) * 4;` | **Valid output:** `20` | Parentheses override precedence. |
| `int x = 1 < 2 < 3;` | **Compiler Error** | `1 < 2` yields `boolean`, which cannot be compared with `< 3`. |
| `int a = 1, b = 2; int c = a = b = 3;` | **Valid output:** `c=3, a=3, b=3` | Assignment is right-associative and returns the assigned value. |
| `"Result: " + 2 + 3` | **Valid output:** `Result: 23` | Left-to-right `String` concatenation. |
| `"Result: " + (2 + 3)` | **Valid output:** `Result: 5` | Parentheses force numeric addition first. |
| `true && (1 / 0 == 0)` | **Short-circuit: no exception** | Right side not evaluated when left side is `false`. |
| `false & (1 / 0 == 0)` | **Runtime Exception** | `&` evaluates both operands; division by zero throws `ArithmeticException`. |
| `true || expensiveCheck()` | **Valid; method skipped** | Short-circuit OR skips right side if left is `true`. |
| `null instanceof String` | **Valid output:** `false` | `instanceof` returns false for `null`. |
| `!5` | **Compiler Error** | `!` requires a `boolean` operand. |
| `void` variable declaration | **Compiler Error** | `void` is not a data type for variables. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Precedence and String Concatenation
```java
public class OperatorOverviewDemo {
    public static void main(String[] args) {
        int value = 2 + 3 * 4;
        System.out.println(value);              // 14

        System.out.println("Sum: " + 2 + 3);    // Sum: 23
        System.out.println("Sum: " + (2 + 3));  // Sum: 5

        int a, b, c;
        c = a = b = 3;                          // right-associative assignment
        System.out.println(a + " " + b + " " + c); // 3 3 3
    }
}
```

### B. Short-Circuit vs. Eager Operators
```java
public class LogicalDemo {
    static boolean fail() {
        throw new RuntimeException("evaluated");
    }

    public static void main(String[] args) {
        System.out.println(false && fail()); // short-circuits; no exception
        System.out.println(true || fail());  // short-circuits; no exception
        System.out.println(true ^ false);    // true (logical XOR: both sides evaluated)
        // System.out.println(false & fail()); // throws RuntimeException
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class OperatorTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: chained comparison
        // boolean bad = 1 < 2 < 3;

        // DOES NOT COMPILE: arithmetic on boolean
        // int x = true + 1;

        // DOES NOT COMPILE: ! requires boolean
        // boolean y = !5;

        System.out.println(null instanceof String); // false
    }
}
```
