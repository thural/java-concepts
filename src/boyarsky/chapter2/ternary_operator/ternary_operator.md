# Making Decisions with the Ternary Operator (OCP Java SE 21 | 1Z0-830)

**Chapter 2: Operators** | Scope: Ternary syntax, boolean condition rules, branch type promotion, nesting, and runtime traps.

---

## 1. Core Concepts & Exam Rules

### A. Syntax and Evaluation
* **Form:** `booleanExpression ? trueExpression : falseExpression`
* **Arity:** The only ternary operator in Java (three operands).
* **Boolean requirement:** The first operand must evaluate to `boolean` (or unboxed `Boolean`). Numeric/object truthiness is not allowed (`1 ? ...` fails to compile).
* **Evaluation rule:** Only **one** of the two branch expressions is evaluated—the selected branch. Side effects in the unselected branch do not run.
* **Expressions only:** A ternary is an expression that produces a value; it cannot replace a statement like `if` when no value is produced.
* **Right-associativity:** Nested ternaries without parentheses group from the right: `a ? b : c ? d : e` is `a ? b : (c ? d : e)`.
* **Precedence:** Lower than comparison/logical operators, higher than assignment; parentheses improve readability and prevent traps.

### B. Branch Type Rules
The resulting type of a ternary expression is determined by the two branch expressions using Java's conditional expression typing rules:
* If both branches are numeric primitives, **numeric promotion** applies (e.g., `condition ? 1 : 2.0` yields `double`).
* If one branch is a primitive and the other is its wrapper, the primitive type may be unboxed/promoted; `Boolean`/`Integer` unboxing of `null` can cause `NullPointerException`.
* If both branches are reference types, the result is a common supertype (or `Object` in some unrelated cases) subject to assignment compatibility.
* A branch can be `null` only when the target type is a reference type.
* `void`-returning method calls cannot be used as branches because they produce no value.

### C. Common Exam Traps
* **Assignment inside condition:** `if (flag = true)` is invalid; in a ternary `flag = true ? a : b` parses as `flag = (true ? a : b)`, while `(flag = true) ? a : b` is valid only if `flag`/assignment yields boolean.
* **Numeric promotion changes result type:** `condition ? 1 : 2.0` is `double`, not `int`.
* **Wrapper null unboxing:** `Integer x = null; int y = flag ? x : 0;` throws `NullPointerException` when `x` is selected.
* **Short-circuit branch selection:** `flag ? methodA() : methodB()` calls only one method.
* **Missing colon/branch:** Both the `?` and `:` expressions are mandatory.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int x = 5 > 3 ? 10 : 20;` | **Valid output:** `10` | Condition true; only first branch evaluated. |
| `int x = 1 ? 10 : 20;` | **Compiler Error** | Condition must be boolean, not int. |
| `int x = true ? 1 : 2.0;` | **Compiler Error** | Conditional expression type is `double`; cannot assign to `int` without cast. |
| `double x = true ? 1 : 2.0;` | **Valid output:** `1.0` | Numeric promotion yields `double`. |
| `String s = false ? "A" : null;` | **Valid output:** `null` | `null` is compatible with reference target. |
| `int x = false ? null : 0;` | **Compiler Error** | `null` cannot be assigned to primitive target. |
| `Integer x = null; int y = true ? x : 0;` | **Runtime Exception** | Unboxing `null` throws `NullPointerException` at runtime. |
| `true ? voidMethod() : 1` | **Compiler Error** | `void` method produces no value. |
| `int x = true ? 1 : 2;` with no parentheses in nested ternary | **Valid, but precedence-sensitive** | Right-associative grouping may differ from visual expectation. |
| `flag = true ? 1 : 0;` | **Valid** | Parsed as `flag = (true ? 1 : 0)`. |
| `(flag = true) ? 1 : 0;` | **Valid if `flag` is boolean** | Parentheses force assignment before the condition. |
| `true ? "A" : 1` | **Valid output type `Object`/common type** | Mixed reference/primitive branches box/promote; verify assignment target. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
public class TernaryDemo {
    public static void main(String[] args) {
        int score = 75;
        String result = score >= 60 ? "Pass" : "Fail";
        System.out.println(result); // Pass

        int max = (10 > 20) ? 10 : 20;
        System.out.println(max); // 20

        double promoted = true ? 1 : 2.0;
        System.out.println(promoted); // 1.0
    }
}
```

### B. Only the Selected Branch Executes
```java
public class TernarySideEffectDemo {
    static int a() {
        System.out.println("a called");
        return 1;
    }

    static int b() {
        System.out.println("b called");
        return 2;
    }

    public static void main(String[] args) {
        int value = true ? a() : b();
        System.out.println(value);
        // Output:
        // a called
        // 1
    }
}
```

### C. Nested Ternary and Precedence
```java
public class NestedTernaryDemo {
    public static void main(String[] args) {
        int score = 85;
        String grade = score >= 90 ? "A"
                     : score >= 80 ? "B"
                     : "C";
        System.out.println(grade); // B

        boolean flag;
        int x = (flag = true) ? 1 : 0; // assignment in condition is boolean here
        System.out.println(flag + " " + x); // true 1
    }
}
```

### D. Edge Cases & Runtime Traps
```java
public class TernaryTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: non-boolean condition
        // int bad = 1 ? 10 : 20;

        // DOES NOT COMPILE: double branch assigned to int
        // int narrowed = true ? 1 : 2.0;

        Integer boxed = null;
        // int value = true ? boxed : 0; // Runtime NPE: unboxing null
        String s = false ? "A" : null;
        System.out.println(s); // null
    }
}
```
