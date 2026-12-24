# Casting & Numeric Promotion (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Primitive Numeric Sizes & Defaults
| Type | Width | Signed? | Range / Default Literal Type |
| :--- | :---: | :---: | :--- |
| `byte` | 8-bit | Yes | `-128` to `127` |
| `short` | 16-bit | Yes | `-32,768` to `32,767` |
| `char` | 16-bit | No (Unicode) | `0` to `65,535` |
| `int` | 32-bit | Yes | `-2,147,483,648` to `2,147,483,647` (**default** for integer literals) |
| `long` | 64-bit | Yes | $-2^{63}$ to $2^{63}-1$ (requires `l`/`L` suffix) |
| `float` | 32-bit | Yes | Floating-point (requires `f`/`F` suffix) |
| `double` | 64-bit | Yes | Floating-point (**default** for decimal literals) |

* **Relative ordering matters:** `byte` / `short` / `char` $\rightarrow$ `int` $\rightarrow$ `long` $\rightarrow$ `float` $\rightarrow$ `double`.

### B. The Four Binary Numeric Promotion Rules
Whenever a binary arithmetic operator (`+`, `-`, `*`, `/`, `%`) is applied:
1. If two values have different data types, Java automatically promotes one operand to the **larger** of the two types.
2. If one value is **integral** and the other is **floating-point**, Java automatically promotes the integral value to the floating-point type.
3. Smaller types—**`byte`, `short`, and `char`**—are **first promoted to `int`** any time they are used with a binary arithmetic operator involving a **variable** (even if neither operand is an `int`).
4. After all promotion occurs and both operands share the same type, the resulting value has that **same promoted data type**.

* **Unary exception:** `++` and `--` are excluded from Rule 3; applying `++` to a `short` still produces a `short` (implicit cast back to the variable's original type).
* **Literal parsing happens first:** Decimal literals default to `double` and integer literals default to `int` *before* promotion or casting is evaluated.

### C. Widening, Narrowing, & Casting Precedence
* **Widening (smaller $\rightarrow$ larger):** Automatic (implicit). No cast required.
* **Narrowing (larger $\rightarrow$ smaller, or floating-point $\rightarrow$ integral):** Requires an explicit cast `(targetType) value`; otherwise **compiler error**.
* **Truncation, not rounding:** Casting a floating-point value to an integral type drops the fractional part (`(int) 1.9` is `1`).
* **Primitives vs. objects:** Casting a primitive can change its data type and value; casting an object only changes the reference type, not the underlying object on the heap.
* **Syntax:** Cast must precede the value; `10(long)` is a **compiler error**.
* **Unary precedence:** Cast is a unary operator—it binds tightly to the single operand immediately to its right, **not** to an entire binary expression unless wrapped in parentheses.

### D. Literals vs. Variables, Overflow, & Underflow
* **Constant-expression exception (Rule 3):** Assigning a **literal/constant** expression to `byte`, `short`, or `char` compiles **only if** the computed value fits within the target type's range.
* **Exception disabled:** Introducing a **variable** forces binary promotion to `int` and requires an explicit cast to assign back to `byte`/`short`/`char`.
* **Overflow / Underflow (Valid at compile time, silent wraparound at runtime):** Forcing an out-of-range value into a smaller primitive via an explicit cast compiles without error and wraps around to the opposite end of the type's range (no exception thrown).

### E. Compound Assignment & Autoboxing Limits
* **Compound assignment (`+=`, `-=`, `*=`, `/=`):**
  * Performs an **implicit cast** back to the data type of the left-hand variable after promoting and evaluating the expression.
  * The left-hand variable **must already be declared**; cannot declare and use a compound operator in one statement.
* **No simultaneous widening + autoboxing:**
  * Unboxing + implicit widening **compiles** (`Integer` $\rightarrow$ `int` $\rightarrow$ `long`).
  * Direct autoboxing **compiles** (`int` $\rightarrow$ `Integer`).
  * Widening + autoboxing in a single step **fails to compile** (`int` literal cannot become `Long`).

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :---: | :--- |
| `long a = 10; double b = a;` | **Valid** | Implicit widening from `long` to `double` |
| `float y = 2.1;` | **Compiler Error** | `2.1` is a `double` literal; cannot assign to `float` without `f`/`F` or cast |
| `int fish = 1.0;` / `int mammal = 9f;` | **Compiler Error** | Floating-point literals cannot be assigned to integral types without explicit cast |
| `long reptile = (long) 192301398193810323;` | **Compiler Error** | Literal is parsed as `int` *first* and exceeds `int` range; requires `L` suffix |
| `byte gloves = 7 * 10;` / `short boots = 2 + 1;` | **Valid** | Constant expression fits in target smaller type |
| `byte tooBig = 7 * 100;` | **Compiler Error** | Constant result `700` exceeds `byte` max (`127`) |
| `short boots = 2 + hat;` (`byte hat = 1;`) | **Compiler Error** | Variable forces binary promotion to `int`; cannot assign `int` to `short` |
| `short r = (short) (s * t);` | **Valid** | Parentheses evaluate multiplication first; cast narrows `int` result to `short` |
| `short r = (short) s * t;` | **Compiler Error** | Unary cast applies only to `s`; `*` promotes both operands back to `int` |
| `short r = 1 + (short) (s * t);` | **Compiler Error** | Binary `+` promotes the cast `short` result right back to `int` |
| `short zebra = (byte) weight * (byte) height;` | **Compiler Error** | Binary `*` promotes both `byte` operands to `int` |
| `short bird = (short) 1921222;` | **Valid (Overflow)** | Wraps around silently and stores `20678`; no exception thrown |
| `byte start = (byte) (Byte.MAX_VALUE + 1);` | **Valid (Overflow)** | `127 + 1` wraps around silently to `-128` |
| `sheep = sheep * goat;` (`int sheep; long goat;`) | **Compiler Error** | Result promotes to `long`; cannot assign `long` to `int` |
| `sheep *= goat;` (`int sheep; long goat;`) | **Valid** | Compound assignment implicitly casts the `long` result back to `int` |
| `Long badGorilla = 8;` | **Compiler Error** | Cannot both widen (`int` $\rightarrow$ `long`) and autobox (`long` $\rightarrow$ `Long`) in one step |
| `Integer count = Integer.valueOf(9); long ears = count;` | **Valid** | Unboxes `Integer` to `int`, then implicitly widens `int` to `long` |
| `short s = 5; s++;` | **Valid** | Unary `++` excludes Rule 3 promotion and implicitly keeps type `short` |

---

## 2. Code Snippets & Edge-Case Examples

### Core Working Syntax: Promotion, Casting, Compound Assignment, & Unboxing
```java
public class CastingAndPromotionValid {
    public static void main(String[] args) {
        short w = 14;
        float x = 13;
        double y = 30;
        var promotedResult = w * x / y; // short -> int -> float -> double (inferred type: double)

        short mouse = 10;
        short hamster = 3;
        short product = (short) (mouse * hamster);

        byte hat = 1;
        byte gloves = 7 * 10;
        short boots = 2 + 1;

        long reptile = 192301398193810323L;

        int fish = (int) 1.9; // Truncates to 1 (does not round)
        int mammal = (int) 9f;

        long goat = 10;
        int sheep = 5;
        sheep *= goat; // Implicitly casts (long) result back to int

        short counter = 5;
        counter++; // Unary ++ excludes Rule 3 promotion

        Integer count = Integer.valueOf(9);
        long ears = count; // Unboxes Integer -> int, then widens int -> long

        System.out.println(promotedResult + " | " + product + " | " + sheep + " | " + ears);
    }
}
```

### Edge Cases & Compiler/Runtime Traps
```java
public class CastingAndPromotionTraps {
    public static void main(String[] args) {
        short mouse = 10;
        short hamster = 3;

        // short badCast1 = (short) mouse * hamster; // DOES NOT COMPILE: unary cast applies only to mouse; * promotes to int
        // short badCast2 = 1 + (short) (mouse * hamster); // DOES NOT COMPILE: binary + promotes cast short back to int
        // short zebra = (byte) mouse * (byte) hamster; // DOES NOT COMPILE: binary * promotes both bytes to int

        byte hat = 1;
        // short boots = 2 + hat; // DOES NOT COMPILE: variable hat triggers promotion to int
        // byte tooBig = 7 * 100; // DOES NOT COMPILE: 700 exceeds byte range (-128 to 127)

        // float badFloat = 2.1; // DOES NOT COMPILE: 2.1 is double literal
        // int badInt1 = 1.0; // DOES NOT COMPILE: double cannot narrow to int without cast
        // int badInt2 = 9f; // DOES NOT COMPILE: float cannot narrow to int without cast
        // long badLong = (long) 192301398193810323; // DOES NOT COMPILE: literal parsed as int first and is out of range
        // long badSyntax = 10(long); // DOES NOT COMPILE: cast type must precede value

        long goat = 10;
        int sheep = 5;
        // sheep = sheep * goat; // DOES NOT COMPILE: result is long; cannot assign to int without cast

        // Long badGorilla = 8; // DOES NOT COMPILE: cannot widen int -> long and autobox to Long in one step

        // Silent overflow / underflow (compiles and runs with NO runtime exception)
        short bird = (short) 1921222; // Overflow: stored as 20678
        byte start = (byte) (Byte.MAX_VALUE + 1); // Overflow: wraps to -128
        System.out.println(bird + " | " + start);
    }
}
```