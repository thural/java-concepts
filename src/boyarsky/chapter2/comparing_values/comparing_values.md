# Comparing Values (OCP Java SE 21 | 1Z0-830)

**Chapter 2: Operators** | Scope: Equality, relational comparison, logical operators, short-circuiting, and comparison traps.

---

## 1. Core Concepts & Exam Rules

### A. Equality Operators (`==` and `!=`)
* **Primitives:** Compare numeric values after numeric promotion (`int`/`long`/`float`/`double` conversion rules). `boolean` compares only with `boolean`.
* **Reference types:** Compare **references** (whether both point to the same object), not object contents.
  * `==` between unrelated reference types is a **compiler error** if neither type is a subtype of the other (e.g., `String` and `StringBuilder`).
  * `==` with `null` is valid for references: `ref == null`.
  * Primitives cannot be compared with `null` (`int x = null;` or `x == null` → compiler error).
* **Object equality (`equals`):** Classes such as `String` override `equals()` for logical equality; classes that do not override it inherit reference equality. `equals()` on a `null` reference throws `NullPointerException`.

### B. Relational Operators
* `<`, `<=`, `>`, `>=` work only with **numeric primitive** operands (including `char`, promoted to `int`).
* They return `boolean`.
* **Not allowed:** comparing `boolean` values with relational operators, comparing objects directly (`"a" < "b"` is a compiler error), or chaining (`1 < 2 < 3` is a compiler error).
* **`instanceof`:** Type-comparison operator; checks runtime type compatibility and returns `boolean`. `null instanceof T` is `false`.

### C. Logical Operators
| Operator | Name | Operand Type | Short-Circuits? | Result |
| :--- | :--- | :--- | :---: | :--- |
| `&&` | Conditional AND | `boolean` | Yes | `true` only if both true |
| `||` | Conditional OR | `boolean` | Yes | `false` only if both false |
| `&` | Logical AND | `boolean` | No | Evaluates both operands |
| `|` | Logical OR | `boolean` | No | Evaluates both operands |
| `^` | Logical XOR | `boolean` | No | `true` if operands differ |
| `!` | Logical NOT | `boolean` | N/A | Flips boolean |

* **Short-circuit behavior:** `&&` skips the right operand when the left is `false`; `||` skips the right operand when the left is `true`.
* **Eager behavior:** `&` and `|` always evaluate both operands.
* **No numeric truthiness:** Numbers cannot be used as booleans; `if (1)` or `boolean b = 1;` does not compile.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `5 == 5.0` | **Valid output:** `true` | Binary numeric promotion converts `int` to `double`. |
| `'a' < 'b'` | **Valid output:** `true` | `char` promotes to `int` for numeric comparison. |
| `true == true` | **Valid output:** `true` | `boolean` equality is allowed. |
| `true < false` | **Compiler Error** | Relational operators do not accept `boolean`. |
| `"a" < "b"` | **Compiler Error** | Relational operators require numeric primitives. |
| `1 < 2 < 3` | **Compiler Error** | Left comparison yields `boolean`, invalid for `< 3`. |
| `new String("x") == new String("x")` | **Valid output:** `false` | Two distinct objects; reference equality. |
| `"x" == "x"` | **Valid output:** `true` | Both reference the pooled `String` literal. |
| `"x".equals(new String("x"))` | **Valid output:** `true` | `String.equals()` compares characters. |
| `new StringBuilder("x") == new StringBuilder("x")` | **Valid output:** `false` | Distinct objects. |
| `new StringBuilder("x").equals(new StringBuilder("x"))` | **Valid output:** `false` | `StringBuilder` does not override `equals()`. |
| `String s = null; s.equals("x");` | **Runtime Exception** | `NullPointerException` on `null` receiver. |
| `String s = null; s == null` | **Valid output:** `true` | Reference comparison with `null` is safe. |
| `int x = 5; x == null` | **Compiler Error** | Primitive cannot be compared with `null`. |
| `false && methodThatThrows()` | **No exception; right side skipped** | `&&` short-circuits. |
| `false & methodThatThrows()` | **Runtime Exception** | `&` evaluates both operands. |
| `true ^ false` | **Valid output:** `true` | XOR true when operands differ. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Primitive vs. Reference Comparison
```java
public class ComparisonDemo {
    public static void main(String[] args) {
        System.out.println(5 == 5.0);          // true
        System.out.println('a' < 'b');         // true

        String a = "Java";
        String b = "Java";
        String c = new String("Java");
        System.out.println(a == b);            // true (pooled literal)
        System.out.println(a == c);            // false (different objects)
        System.out.println(a.equals(c));       // true (character content)

        System.out.println(null instanceof String); // false
    }
}
```

### B. Logical Operators and Short-Circuiting
```java
public class LogicalOperatorsDemo {
    static boolean explode() {
        System.out.println("right side evaluated");
        return true;
    }

    public static void main(String[] args) {
        System.out.println(false && explode()); // false; no print from explode
        System.out.println(true || explode());  // true; no print from explode
        System.out.println(false & explode());  // prints right side, then false
        System.out.println(true ^ true);        // false
        System.out.println(!true);              // false
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class ComparisonTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: relational on boolean
        // boolean b = true < false;

        // DOES NOT COMPILE: relational on objects
        // boolean c = "a" < "b";

        // DOES NOT COMPILE: primitive with null
        // int x = 5; boolean d = (x == null);

        // DOES NOT COMPILE: incomparable reference types
        // boolean e = new StringBuilder("a") == "a";

        String s = null;
        System.out.println(s == null);        // true
        // System.out.println(s.equals("x")); // NPE at runtime
    }
}
```
