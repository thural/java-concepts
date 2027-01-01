# Calculating with Math APIs (OCP Java SE 21 | 1Z0-830)

**Chapter 4: Core APIs** | Scope: Common `java.lang.Math` methods, rounding behavior, overloads, and numeric edge cases.

---

## 1. Core Concepts & Exam Rules

### A. Common `Math` Methods
| Method | Behavior | Return Type |
| :--- | :--- | :--- |
| `Math.min(a, b)` / `Math.max(a, b)` | Returns smaller/larger value | Matches promoted numeric type |
| `Math.abs(x)` | Absolute value | `int`, `long`, `float`, or `double` |
| `Math.round(x)` | Rounds to nearest integer; ties round toward positive infinity | `long` for `float`/`double`; `int` for `float`? See rules below |
| `Math.ceil(x)` | Smallest `double` >= argument | `double` |
| `Math.floor(x)` | Largest `double` <= argument | `double` |
| `Math.pow(base, exp)` | Raises base to exponent | `double` |
| `Math.sqrt(x)` | Square root | `double` |
| `Math.random()` | Uniform `double` in `[0.0, 1.0)` | `double` |
| `Math.ceilDiv(a, b)` / `Math.floorDiv(a, b)` | Integer ceiling/floor division (Java 18+) | integral type |

### B. Rounding and Conversion Rules
* **`Math.round(double)` → `long`; `Math.round(float)` → `int`.**
* **`.5` tie behavior:** `Math.round(1.5)` → `2`, `Math.round(-1.5)` → `-1` (ties toward positive infinity, not "half away from zero").
* **`Math.ceil`/`Math.floor` return `double`**, even for integral arguments (`Math.ceil(3.1)` returns `4.0`).
* **`Math.abs(Integer.MIN_VALUE)`** overflows and returns `Integer.MIN_VALUE` (negative); same issue for `Long.MIN_VALUE`.
* **`Math.pow`/`sqrt` special values:** `Math.sqrt(-1)` → `NaN`, `Math.pow(0, 0)` → `1.0`, invalid operations may produce `NaN` or `Infinity`.
* **Overload resolution:** Numeric arguments promote to the widest applicable parameter; `Math.max(1, 2L)` returns `long`.
* **No exact integer exponent operator:** Java has no `**`; use `Math.pow` or multiplication.

---

### C. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Math.round(4.6)` | **Valid output:** `5L` | Nearest integer, returns `long`. |
| `int x = Math.round(4.6);` | **Compiler Error** | `Math.round(double)` returns `long`, cannot narrow implicitly to `int`. |
| `Math.round(-1.5)` | **Valid output:** `-1L` | Ties round toward positive infinity. |
| `Math.ceil(3.1)` | **Valid output:** `4.0` | Return type is `double`. |
| `int c = Math.ceil(3.1);` | **Compiler Error** | Cannot assign `double` to `int` without cast. |
| `Math.max(1, 2.5)` | **Valid output:** `2.5` | `int` promotes to `double`. |
| `Math.abs(Integer.MIN_VALUE)` | **Valid output:** negative value | Integer overflow; cannot represent positive counterpart. |
| `Math.sqrt(-1)` | **Valid output:** `NaN` | No exception; double result is NaN. |
| `Math.pow(2, 3)` | **Valid output:** `8.0` | Returns `double`. |
| `Math.random()` | **Valid output:** `[0.0, 1.0)` | Never returns 1.0. |
| `Math.floorDiv(-7, 2)` | **Valid output:** `-4` | Rounds toward negative infinity, unlike `/` truncation (`-3`). |
| `Math.ceilDiv(-7, 2)` | **Valid output:** `-3` | Rounds toward positive infinity. |
| `Math.round(Double.NaN)` | **Valid output:** `0L` | NaN maps to 0 for `round`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
public class MathApiDemo {
    public static void main(String[] args) {
        System.out.println(Math.min(3, 7));        // 3
        System.out.println(Math.max(3, 7));        // 7
        System.out.println(Math.abs(-5));          // 5
        System.out.println(Math.round(4.6));       // 5
        System.out.println(Math.round(-1.5));      // -1
        System.out.println(Math.ceil(2.1));        // 3.0
        System.out.println(Math.floor(2.9));       // 2.0
        System.out.println(Math.pow(2, 3));        // 8.0
        System.out.println(Math.sqrt(16));         // 4.0
        System.out.println((int) (Math.random() * 10)); // 0..9
    }
}
```

### B. Edge Cases & Runtime Traps
```java
public class MathTraps {
    public static void main(String[] args) {
        System.out.println(Math.abs(Integer.MIN_VALUE)); // -2147483648 (overflow)
        System.out.println(Math.sqrt(-1));               // NaN
        System.out.println(Math.round(Double.NaN));      // 0
        System.out.println(Math.pow(0, 0));              // 1.0
        System.out.println(Math.floorDiv(-7, 2));        // -4
        System.out.println(-7 / 2);                      // -3
    }
}
```
