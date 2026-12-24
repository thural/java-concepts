# Looping & Iteration Constructs (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Entry-Controlled vs. Exit-Controlled Loops: `while` and `do/while`
Both loops repeat a block as long as a strict `boolean` expression evaluates to `true`.

* **`while` loop (entry-controlled):**
  * Evaluates the `boolean` condition *before* each iteration.
  * If the condition is initially `false`, the loop body executes **0 times**.
  * No trailing semicolon after `while (condition)`. Placing one (`while (x < 5);`) creates an empty loop body (often causing an infinite loop if the variable never changes).
* **`do/while` loop (exit-controlled):**
  * Executes the loop body *first*, then evaluates the `boolean` condition.
  * Guaranteed to execute **at least 1 time**, even if the condition is initially `false`.
  * **Mandatory trailing semicolon (`;`):** `do { ... } while (condition);` — omitting `;` is a **compiler error**.
* **Condition type:** Must evaluate strictly to `boolean` (or unboxed `Boolean`). Numeric or object expressions (e.g., `while (1)`) fail to compile.
* **Infinite loops & unreachable code:**
  * Failing to update the loop variable inside a `while` loop produces an infinite loop at **runtime** (compiles cleanly).
  * `while (true) { ... }` is valid. Placing code directly after an unconditional infinite loop without a reachable `break` or `return` triggers an **unreachable statement compiler error**.

### B. Standard `for` Loop
Syntax: `for (initialization; booleanExpression; updateStatement) { ... }`

* **All three sections are optional:** `for (;;) { ... }` is a valid infinite loop.
* **Initialization block:**
  * Executes **exactly once** before the loop begins.
  * Multiple variables may be declared, **but they must share the same data type** (e.g., `for (int i = 0, j = 6; ...)` is valid; listing two types like `for (int i = 0, long j = 6; ...)` is a **compiler error**).
  * **Variable scope:** Variables declared in the initialization block exist *only* inside the `for` loop. Accessing them after the loop causes a **compiler error**.
  * Variables already declared *before* the loop can be reassigned in the initialization block without redeclaring them.
* **Boolean expression:**
  * Checked *before* every iteration (entry-controlled; minimum **0** executions).
  * If omitted, defaults to `true`.
* **Update statement:**
  * Executes at the **end** of each iteration, *after* the loop body finishes and *before* the boolean expression is re-checked.
  * Can contain multiple comma-separated update expressions (e.g., `i++, j -= 2`).

### C. Enhanced `for` (`for-each`) Loop
Syntax: `for (DataType name : collectionOrArray) { ... }`

* **Valid right-hand targets:** Any Java array or any object implementing `java.lang.Iterable` (e.g., `List`, `Set`).
* **Invalid right-hand targets (compiler error):**
  * `Map` directly (does not implement `Iterable`).
  * `String` (does not implement `Iterable`).
  * Primitives or arbitrary non-`Iterable` objects.
* **Type compatibility:** The loop variable's `DataType` must be compatible with every element in the source array or collection. Incompatible types cause a **compiler error**.
* **Limitations:** No built-in index variable (cannot easily iterate in reverse or access `array[i]` unless you track an index manually, and cannot cleanly remove/replace elements via index).

### D. Loop Comparison Matrix
| Loop Construct | Condition Checked | Minimum Executions | Requires Trailing `;` | Typical Use Case |
| :--- | :--- | :---: | :---: | :--- |
| `while` | Before body | 0 | No | Unknown number of iterations |
| `do/while` | After body | 1 | **Yes** | Must execute body at least once |
| Standard `for` | Before body | 0 | No | Known count, index access, or multi-variable updates |
| Enhanced `for` | Implicit (iterator) | 0 | No | Clean sequential traversal of arrays or `Iterable` |

### E. Control-Transfer Statements: `break`, `continue`, and Labels
* **`break`:** Immediately terminates the innermost enclosing loop (or the labeled loop if a label is specified).
* **`continue`:** Immediately skips the rest of the current iteration and jumps to the loop's update/condition check (or the labeled outer loop's next iteration if a label is specified).
* **Labels (`LABEL_NAME:`):** Placed directly before a loop statement. Allow `break LABEL_NAME;` or `continue LABEL_NAME;` to transfer control to an outer loop in nested structures.
* **Unreachable code trap:** Placing any statement directly after `break;` or `continue;` in the same block causes a **compiler error** (`unreachable statement`).

---

## 2. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `do { x++; } while (x < 5)` (missing `;`) | **Compiler Error** | Trailing semicolon is mandatory on `do/while`. |
| `for (int i = 0, long j = 0; i < 5; i++)` | **Compiler Error** | Multiple variables in `for` initialization must share one data type. |
| Reading loop variable `i` declared in `for (int i = 0; ...)` after the loop | **Compiler Error** | Variable is out of scope outside the `for` loop. |
| `for (int c : "Java")` or `for (var entry : map)` | **Compiler Error** | `String` and `Map` do not implement `Iterable`. |
| `for (String s : intArray)` | **Compiler Error** | Loop variable type incompatible with source element type. |
| Statement placed directly after unconditional `while (true) {}` (no `break`/`return`) | **Compiler Error** | Unreachable statement. |
| Statement placed directly after `break;` or `continue;` in the same block | **Compiler Error** | Unreachable statement. |
| `for (int i = 0; i <= arr.length; i++) { arr[i]; }` | **Runtime Exception** | Off-by-one bug throws `ArrayIndexOutOfBoundsException` when `i == arr.length`. |
| `while (x < 5) { System.out.println(x); }` (never updating `x`) | **Infinite Loop (Runtime)** | Compiles cleanly; runs forever. |
| `for (;;) { break; }` | **Valid** | All three sections optional; exits immediately on `break`. |
| `for (int i = 0, j = 6; i < 4 && j > 2; i++, j -= 2)` | **Valid Output** | Runs 2 iterations (`i=0,j=6` and `i=1,j=4`). |
| `break OUTER;` inside nested loop | **Valid Output** | Exits both inner and outer loops immediately. |

---

## 3. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. `while` vs. `do/while` Entry and Exit Control
```java
public class WhileAndDoWhileDemo {
    public static void main(String[] args) {
        int whileCount = 5;
        while (whileCount < 5) {
            whileCount++; // Never executes: condition is initially false
        }
        System.out.println("whileCount = " + whileCount); // 5

        int doWhileCount = 5;
        do {
            doWhileCount++; // Executes once before checking condition
        } while (doWhileCount < 5);
        System.out.println("doWhileCount = " + doWhileCount); // 6
    }
}
```

#### 2. Multi-Variable Standard `for` Loop
```java
public class MultiVariableForLoop {
    public static void main(String[] args) {
        int sum = 0;
        for (int i = 0, j = 6; i < 4 && j > 2; i++, j -= 2) {
            sum += i + j; // Iteration 1: 0+6=6 | Iteration 2: 6+(1+4)=11
        }
        System.out.println("sum = " + sum); // 11
    }
}
```

#### 3. Enhanced `for` (`for-each`) Loop on Arrays and Reverse Standard `for`
```java
public class ArrayIterationDemo {
    public static void main(String[] args) {
        String[] weather = {"Sunny", "Rainy", "Cloudy"};

        for (String condition : weather) {
            System.out.print(condition + " ");
        }
        System.out.println();

        for (int i = weather.length - 1; i >= 0; i--) {
            System.out.print(weather[i] + " ");
        }
        System.out.println();
    }
}
```

#### 4. Labeled `break` and Unlabeled `continue` in Nested Loops
```java
public class LabeledLoopDemo {
    public static void main(String[] args) {
        int count = 0;
        OUTER: for (int row = 1; row <= 3; row++) {
            for (int col = 1; col <= 3; col++) {
                if (col == 2) continue;
                if (row == 2 && col == 3) break OUTER; // Exits both loops
                count++;
            }
        }
        System.out.println("count = " + count); // 3
    }
}
```

### B. Edge Cases & Compiler/Runtime Traps

#### 1. Syntax, Scope, and Type-Compatibility Compiler Errors
```java
public class LoopCompilerTraps {
    public static void main(String[] args) {
        int value = 0;

        // do { value++; } while (value < 5) // DOES NOT COMPILE: missing trailing semicolon

        // for (int i = 0, long j = 0; i < 3; i++) {} // DOES NOT COMPILE: mixed data types in initialization

        for (int index = 0; index < 3; index++) {
            value += index;
        }
        // System.out.println(index); // DOES NOT COMPILE: index is out of scope outside the for loop

        String text = "Java";
        // for (char c : text) {} // DOES NOT COMPILE: String does not implement Iterable

        int[] numbers = {1, 2, 3};
        // for (String num : numbers) {} // DOES NOT COMPILE: incompatible types (int cannot be converted to String)

        while (true) {
            break;
            // System.out.println("Unreachable"); // DOES NOT COMPILE: unreachable statement
        }
    }
}
```

#### 2. Off-by-One Runtime Trap & Unreachable Code After Infinite Loop
```java
public class LoopRuntimeAndUnreachableTraps {
    public static void main(String[] args) {
        String[] weather = {"Sunny", "Rainy"};

        // Compiles cleanly, throws ArrayIndexOutOfBoundsException at runtime (i == weather.length)
        for (int i = 0; i <= weather.length; i++) {
            System.out.println(weather[i]);
        }

        // Unconditional infinite loop followed by a statement:
        // while (true) {
        //     System.out.println("Forever");
        // }
        // System.out.println("Done"); // DOES NOT COMPILE: unreachable statement
    }
}
```