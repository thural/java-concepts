# Assigning Values (OCP Java SE 21 | 1Z0-830)

**Chapter 2: Operators** | Scope: Simple and compound assignment, assignment expressions, implicit casts, chained assignment, and assignment traps.

---

## 1. Core Concepts & Exam Rules

### A. Simple Assignment (`=`)
* **Syntax:** `targetVariable = expression;`
* **Direction:** Right-to-left; the expression on the right is evaluated, then assigned to the variable on the left.
* **Left-hand side must be assignable:** A variable, field, array element, or dereferenced field—never a literal, method call result, or `final` variable.
* **Assignment is an expression:** It yields the assigned value, so it can appear inside a larger expression or another assignment.
* **Type compatibility:** The expression type must be assignable to the variable's type (identity, widening, boxing/unboxing rules, or explicit cast).
* **Chained assignment:** `a = b = c = 5;` is right-associative (`a = (b = (c = 5))`). All targets receive the same value; types must be compatible with the assigned value.

---

### B. Compound Assignment Operators
* `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`
* **Equivalent form but with implicit cast:** `x op= y` behaves like `x = (TypeOfX) (x op y)`, except the left-hand operand is evaluated only once.
* **Implicit narrow cast:** Compound assignment automatically casts the result back to the left variable's type—so narrowing compound assignments compile without an explicit cast.
* **Left variable must already be declared:** You cannot declare and compound-assign to a new variable in one statement.
* **String `+=`:** Valid; performs string concatenation and reassigns the reference.

---

### C. Assignment Expression Rules and Common Traps
* **Assignment inside conditions:** `if (x = 5)` is a **compiler error** in Java because the assignment expression's type is `int`, not `boolean` (Java does not treat numbers as booleans). Parenthesize/compare as needed (`if ((x = 5) == 5)`).
* **Return/assignment to `final`:** Reassigning a `final` variable is a compiler error.
* **Narrowing in simple assignment:** `byte b = 10;` is valid for a constant expression that fits; `int i = 10; byte b = i;` is a compiler error without a cast.
* **Assignment does not create a copy of objects:** Assigning a reference copies the **reference**, so both variables point to the same object.
* **Evaluation order:** In `arr[index++] = value;`, the array reference and index are evaluated before the right-hand side/assignment; avoid side-effect-heavy expressions in exam code.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int x = 5; x = 10;` | **Valid output:** `10` | Simple reassignment. |
| `int a, b, c; a = b = c = 5;` | **Valid output:** all `5` | Right-associative chained assignment. |
| `byte b = 10; b += 5;` | **Valid output:** `15` | Compound assignment includes implicit narrowing cast. |
| `byte b = 10; b = b + 5;` | **Compiler Error** | `b + 5` promotes to `int`; cannot assign `int` to `byte` without cast. |
| `int x = 5; if (x = 1) {}` | **Compiler Error** | Assignment expression yields `int`, not `boolean`. |
| `final int x = 1; x = 2;` | **Compiler Error** | Cannot reassign a `final` variable. |
| `5 = x;` or `method() = 3;` | **Compiler Error** | Left-hand side is not a variable. |
| `int i = 10; byte b = i;` | **Compiler Error** | Variable narrowing requires explicit cast. |
| `byte b = 10;` | **Valid** | Constant expression `10` fits in `byte` range. |
| `String s = "a"; s += 1;` | **Valid output:** `a1` | `+=` on `String` concatenates and reassigns. |
| `Object o = new StringBuilder(); o = "text";` | **Valid** | Both `StringBuilder` and `String` are assignable to `Object`; reassignment changes only the reference. |
| `int a = 1; int b = 0; int c = (b = a = 3);` | **Valid output:** `a=3, b=3, c=3` | Chained assignment returns the assigned value. |
| `boolean flag = false; flag = 1 == 1;` | **Valid output:** `true` | Assignment of a `boolean` expression. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Compound Assignment and Implicit Cast
```java
public class AssignmentDemo {
    public static void main(String[] args) {
        int total = 5;
        total += 3 * 2;          // total = total + (3 * 2) = 11
        System.out.println(total); // 11

        byte b = 127;
        b += 1;                  // implicit cast back to byte: wraps to -128
        System.out.println(b);   // -128

        String text = "OCP";
        text += " 21";
        System.out.println(text); // OCP 21
    }
}
```

### B. Chained Assignment
```java
public class ChainDemo {
    public static void main(String[] args) {
        int a, b, c;
        a = b = c = 7;
        System.out.println(a + " " + b + " " + c); // 7 7 7

        int x = 1;
        int y = (x = 4) + x; // left-to-right: (x = 4) -> 4, then x -> 4
        System.out.println(x + " " + y); // 4 8
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class AssignmentTraps {
    public static void main(String[] args) {
        int x = 5;
        // if (x = 1) { }       // DOES NOT COMPILE: int is not boolean
        if ((x = 1) == 1) {     // Valid
            System.out.println("assigned and compared: " + x); // assigned and compared: 1
        }

        final int limit = 10;
        // limit = 20;          // DOES NOT COMPILE: final reassignment

        // byte bad = x;        // DOES NOT COMPILE: narrowing requires cast
        byte good = (byte) x;
        System.out.println(good);
    }
}
```
