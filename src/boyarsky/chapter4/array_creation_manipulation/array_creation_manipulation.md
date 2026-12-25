# Array Creation & Manipulation (OCP Java SE 21 | 1Z0-830)

**Chapter 4: Core APIs** | Scope: Single- and multidimensional array declaration, instantiation, anonymous initializers, zero-indexed access, `length` vs. `length()`, default values, reference equality, and compiler/runtime traps.

---

## 1. Core Concepts & Exam Rules

### A. Fundamental Characteristics
* An array is an **ordered, fixed-size** object that holds elements of the **same type** (either primitives or object references).
* **Size is immutable:** Once instantiated, an array's length cannot grow or shrink.
* **Elements are mutable:** Existing slots can be reassigned to new values of a compatible type.
* **Zero-indexed:** Valid indices run strictly from `0` to `array.length - 1`.
* **Equality trap:** Arrays do **not** override `Object.equals()`. Calling `array1.equals(array2)` checks **reference equality** (`==`), not element equality.

### B. Single-Dimensional Declaration & Instantiation
* Square brackets `[]` may be placed either after the type or after the variable name:
  * `int[] numbers;` (preferred convention)
  * `int numbers[];` (valid, common on the exam)
* **Multiple declarations on one line:** Bracket placement dictates each variable's type.

| Declaration | Variable 1 Type | Variable 2 Type |
| :--- | :--- | :--- |
| `int[] ids, types;` | `int[]` | `int[]` |
| `int ids[], types;` | `int[]` | `int` (primitive) |
| `int[] vars4[], space[][];` | `int[][]` (2D) | `int[][][]` (3D) |

* **Instantiation with `new`:** Allocates memory of fixed length and fills every slot with its type's default value:
  * Numeric primitives (`byte`, `short`, `int`, `long`, `float`, `double`, `char`): `0` / `0.0` / `'\u0000'`
  * `boolean`: `false`
  * Reference types (e.g., `String`, custom classes, inner arrays): `null`
* **Inline / Anonymous array initialization:**
  * `int[] moreNumbers = new int[] {42, 55, 99};` — Valid for declaration, reassignment, and method arguments.
  * `int[] shortcut = {42, 55, 99};` — Valid **only** when combined with variable declaration on the same statement.
  * **Compiler trap:** Reassigning an already-declared variable using `{...}` without `new type[]` does **not** compile.
  * **Compiler trap:** Specifying a size inside brackets alongside an initializer list (e.g., `new int[3] {1, 2, 3}`) does **not** compile.

### C. `length` Field vs. `length()` Method & Indexing
| Expression | Category | Result / Behavior |
| :--- | :--- | :--- |
| `array.length` | Final **field (property)** on arrays | Returns total capacity (number of slots); no parentheses |
| `string.length()` | **Method** on `String` | Returns character count; requires parentheses |
| `array.length()` | **Compiler Error** | Arrays do not define a `length()` method |
| `array[array.length]` | **Runtime Exception** | `ArrayIndexOutOfBoundsException` |
| `array[array.length - 1]` | Valid access | Returns the last element of a non-empty array |
| `new String[0][0]` (accessing `[0]`) | **Runtime Exception** | `ArrayIndexOutOfBoundsException` (length is `0`) |

### D. Multidimensional & Asymmetric (Jagged) Arrays
* A multidimensional array is an **array of arrays**. Each inner array is an independent object on the heap.
* **Valid 2D declarations:** `int[][] a;`, `int[] b[];`, `int c[][];`
* **Partial instantiation rule:**
  * You **must** specify at least the **first (leftmost)** dimension when using `new`.
  * `new int[4][]` is **valid** (creates an outer array of 4 `null` `int[]` references).
  * `new int[][4]` is a **compiler error** (first dimension omitted).
  * `new int[][]` is a **compiler error** (no dimension specified).
* **Asymmetric (jagged) sizes:** Inner arrays do not need to share the same length:
  * `int[][] differentSizes = {{1, 4}, {3}, {9, 8, 7}};`
  * Outer length: `differentSizes.length` (`3`).
  * Inner row length: `differentSizes[i].length` (`2`, `1`, and `3`, respectively).
* **Addressing syntax:** Access elements with chained brackets (`matrix[0][1]`), **never** comma-separated indices (`matrix[0, 1]` is a compiler error).
* **Null inner array trap:** Accessing `grid[0][0]` on `new int[2][]` before assigning `grid[0]` compiles cleanly and throws **`NullPointerException`** at runtime because `grid[0]` is `null`.

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int ids[], types; types = 4;` | **Valid** | `ids` is `int[]`; `types` is primitive `int` |
| `int[] c; c = new int[] {1, 2, 3};` | **Valid** | Explicit `new int[]` required for reassignment |
| `int[] c; c = {1, 2, 3};` | **Compiler Error** | Array initializer shortcut allowed only at declaration |
| `int[] bad = new int[2] {1, 2};` | **Compiler Error** | Cannot specify both dimension size and initializer list |
| `int[] bad = new int[];` | **Compiler Error** | First dimension size is missing |
| `int[][] bad = new int[][4];` | **Compiler Error** | First dimension size must be specified |
| `int x = nums.length();` | **Compiler Error** | `length` on arrays is a field, not a method |
| `int x = matrix[0, 1];` | **Compiler Error** | Invalid array indexing syntax; use `matrix[0][1]` |
| `String[] a = new String[1]; a[0]` | **Valid output:** `null` | Unassigned reference slot defaults to `null` |
| `String[] a = new String[1]; a[0].length()` | **Runtime Exception** | `NullPointerException` (invoking method on `null`) |
| `int[] n = new int[3]; n[3] = 1;` | **Runtime Exception** | `ArrayIndexOutOfBoundsException` (valid indices: `0..2`) |
| `for (int i = 0; i <= n.length; i++) n[i] = i;` | **Runtime Exception** | `ArrayIndexOutOfBoundsException` when `i == n.length` |
| `int[][] g = new int[2][]; g[0][0];` | **Runtime Exception** | `NullPointerException` (`g[0]` is `null`) |
| `new String[]{"a"}.equals(new String[]{"a"})` | **Valid output:** `false` | Arrays inherit `Object.equals()` (reference comparison) |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Declaration, Defaults, `length` vs. `length()`, and Inline Initialization
```java
public class SingleDimensionalArrayDemo {
    public static void main(String[] args) {
        int[] defaultNumbers = new int[3];
        int[] explicitNumbers = new int[] {42, 55, 99};
        int[] shortcutNumbers = {10, 20, 30};

        int ids[], count; // ids is int[], count is primitive int
        ids = new int[] {1, 2, 3};
        count = 4;

        String[] birds = new String[3];
        birds[0] = "Hawk";
        birds[2] = "Owl";

        System.out.println(defaultNumbers[0]);             // 0
        System.out.println(explicitNumbers.length);        // 3
        System.out.println(shortcutNumbers[2]);            // 30
        System.out.println(ids.length + count);            // 7
        System.out.println(birds[1]);                      // null
        System.out.println(birds[0].length());             // 4
    }
}
```

#### 2. Multidimensional and Asymmetric (Jagged) Arrays
```java
public class MultidimensionalArrayDemo {
    public static void main(String[] args) {
        String[][] rectangle = new String[3][2];
        rectangle[0][1] = "set";

        int[][] jagged = new int[3][];
        jagged[0] = new int[] {1, 2};
        jagged[1] = new int[3];
        jagged[2] = new int[] {4};

        int[][] inlineJagged = {{1, 4}, {3}, {9, 8, 7}};

        System.out.println(rectangle[0][0] + ":" + rectangle[0][1]); // null:set
        System.out.println(jagged.length + ":" + jagged[1].length + ":" + jagged[1][2]); // 3:3:0
        System.out.println(inlineJagged[2][2]); // 7
    }
}
```

#### 3. Safe Traversal & Reference Equality
```java
public class ArrayTraversalAndEqualityDemo {
    public static void main(String[] args) {
        int[] values = {10, 20, 30};
        for (int i = 0; i < values.length; i++) {
            System.out.print(values[i] + " "); // 10 20 30
        }
        System.out.println();

        String[] first = {"Java"};
        String[] second = {"Java"};
        System.out.println(first.equals(second)); // false: reference equality
        System.out.println(first == second);      // false
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### 1. Compiler Errors
```java
public class ArrayCompilerTraps {
    public static void main(String[] args) {
        int[] numbers;
        // numbers = {1, 2, 3};                // DOES NOT COMPILE: shortcut initializer only valid at declaration
        // int[] sized = new int[2] {1, 2};    // DOES NOT COMPILE: cannot specify size with initializer list
        // int[] missingSize = new int[];      // DOES NOT COMPILE: missing array dimension
        // int[][] bad2D = new int[][4];       // DOES NOT COMPILE: first dimension must be specified

        int[] valid = {1, 2, 3};
        // int len = valid.length();           // DOES NOT COMPILE: length is a field, not a method

        int[][] grid = new int[2][2];
        // int cell = grid[0, 1];              // DOES NOT COMPILE: invalid indexing syntax; use grid[0][1]

        // int ids[], types;
        // types = new int[] {1, 2};           // DOES NOT COMPILE: types is primitive int, not int[]
    }
}
```

#### 2. Runtime Exceptions
```java
public class ArrayRuntimeTraps {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30};
        // Throws ArrayIndexOutOfBoundsException at runtime (i == 3)
        for (int i = 0; i <= numbers.length; i++) {
            System.out.print(numbers[i] + " ");
        }

        // Throws ArrayIndexOutOfBoundsException at runtime (length is 0)
        String[] empty = new String[0];
        System.out.println(empty[0]);

        // Throws NullPointerException at runtime (unassigned slot is null)
        String[] words = new String[2];
        System.out.println(words[0].length());

        // Throws NullPointerException at runtime (inner array is null)
        int[][] partial = new int[2][];
        System.out.println(partial[0][0]);
    }
}
```