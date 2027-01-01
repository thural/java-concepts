# String & StringBuilder Operations (OCP Java SE 21 | 1Z0-830)

Chapter 4: Core APIs — *Manipulate text, including text blocks, using `String` and `StringBuilder` classes.*

---

## 1. Core Concepts & Exam Rules

### A. Mutability & Indexing Fundamentals
* **Reference types:** Both `String` and `StringBuilder` are classes in `java.lang` (automatically imported). Objects are accessed via reference variables pointing to the heap.
* **Zero-based indexing:** First character sits at index `0`; last character sits at index `length() - 1`.
* **Immutability vs. mutability:**
  * `String` is **immutable** — its character sequence can never change after creation. Calling a method on a `String` without assigning the return value discards the new object and leaves the original unchanged.
  * `StringBuilder` is **mutable** — methods such as `append()` modify its contents in place.

---

### B. Common Methods: `String` vs. `StringBuilder`

| Method Signature | Return Type | Behavior | Key OCP Exam Trap |
| :--- | :--- | :--- | :--- |
| `length()` | `int` | Returns total character count | Method with `()`, not `.length` field (arrays) |
| `charAt(int index)` | `char` | Returns character at zero-based `index` | `index < 0` or `index >= length()` throws `StringIndexOutOfBoundsException` |
| `indexOf(String str)` | `int` | First matching index, or `-1` if not found | Never throws on no match; returns `-1` |
| `indexOf(String str, int fromIndex)` | `int` | Searches forward starting at `fromIndex` | Negative `fromIndex` starts at `0`; `StringBuilder` rejects `char`/`int` |
| `substring(int beginIndex)` | `String` | Characters from `beginIndex` to end | `beginIndex == length()` returns `""`, not an exception |
| `substring(int beginIndex, int endIndex)` | `String` | `beginIndex` (inclusive) to `endIndex` (exclusive) | Always returns a `String`; **does not mutate** `StringBuilder` |

#### Subtle Method Rules & Java 21 Additions
* **`StringBuilder.indexOf()` rejects `char` and `int`:**
  * `String` declares `indexOf(int ch)` and `indexOf(int ch, int fromIndex)` (so a `char` literal like `'a'` widens to `int` and compiles).
  * Java 21 also adds range overloads on `String`: `indexOf(int ch, int beginIndex, int endIndex)` and `indexOf(String str, int beginIndex, int endIndex)`.
  * `StringBuilder` **only** declares `indexOf(String str)` and `indexOf(String str, int fromIndex)`. Calling `sb.indexOf('a')` is a **compiler error**.
* **`substring()` length & boundary rules:**
  * Returned length is always `endIndex - beginIndex`.
  * `beginIndex == endIndex` (within `0` to `length()`) returns `""`.
  * `beginIndex < 0`, `endIndex > length()`, or `beginIndex > endIndex` throws `StringIndexOutOfBoundsException` (a subclass of `IndexOutOfBoundsException`) at **runtime**.
* **`substring()` never mutates `StringBuilder`:**
  * `sb.substring(0, 3)` returns a new `String` and leaves `sb` completely unchanged.
* **No-op `String` returns:**
  * When `trim()` or `substring(0)` has nothing to modify, Java returns the existing `this` reference rather than allocating a new `String`.

---

### C. Reference Equality (`==`) vs. Logical Equality (`equals()`)
* **`==` (reference equality):** Checks whether two reference variables hold the exact same memory address (point to the exact same object on the heap).
* **`equals()` (logical equality):** Inherited from `Object`; behavior depends on whether the class overrides it:
  * `String` **overrides** `equals()` — compares the exact sequence of characters, case-sensitively (`"Java".equals("java")` is `false`).
  * `StringBuilder` **does not override** `equals()` — inherits `Object.equals()`, which executes `this == obj`. Two separate `StringBuilder` instances with identical text return `false` for both `==` and `equals()`.
  * **Java 11+ content comparison:** `sb1.compareTo(sb2) == 0` checks whether two `StringBuilder` objects contain the same character sequence.
* **String pool & compile-time folding:**
  * String literals (e.g., `"Java"`) are stored in the shared **String pool**.
  * Compile-time constant concatenation (`"Ja" + "va"`) is folded by the compiler into `"Java"` and reuses the pooled reference (`==` is `true`).
  * Runtime `String` creation bypasses the pool and allocates a new heap object (`==` with a literal is `false`, `equals()` is `true`):
    * `new String("Java")`
    * Transforming methods that alter the text (e.g., `" Java".trim()`, `sb.toString()`)
    * Concatenating a non-`final` variable (e.g., `a + "va"`)
  * Calling `.intern()` returns the pooled reference for that character sequence.

| Expression (Identical Text) | Result | Exact Reason |
| :--- | :--- | :--- |
| `s1 == s2` (both literals or compile-time constants) | `true` | Both point to the same pooled `String` |
| `s1 == s2` (`new String` or runtime result) | `false` | Distinct objects on the heap |
| `s1.equals(s2)` (`String` vs. `String`) | `true` | `String.equals()` compares character sequence |
| `sb1 == sb2` (two `new StringBuilder`) | `false` | `StringBuilder` is never pooled |
| `sb1.equals(sb2)` (two `new StringBuilder`) | `false` | Inherits `Object.equals()` (same as `==`) |
| `sb1.toString().equals(sb2.toString())` | `true` | Converts both to `String` before comparing |
| `s1 == sb1` (`String` vs. `StringBuilder`) | **Compiler Error** | Incomparable types for `==` |
| `s1.equals(sb1)` (`String` vs. `StringBuilder`) | `false` | `equals(Object)` compiles; runtime types differ |

---

### D. Extended `String` and `StringBuilder` APIs

#### Additional `String` Methods
| Method | Behavior / Key Trap |
| :--- | :--- |
| `contains(CharSequence)` | Returns `true` if the sequence occurs; does not throw on no match. |
| `startsWith(String)` / `startsWith(String, int)` | Checks prefix; offset variant checks at `offset`. |
| `endsWith(String)` | Checks suffix. |
| `replace(char, char)` / `replace(CharSequence, CharSequence)` | Returns a new `String`; does not mutate the original. |
| `replaceAll(String regex, String replacement)` / `replaceFirst(...)` | Regex-based; replacement backreferences use `$`; invalid regex throws `PatternSyntaxException`. |
| `strip()`, `stripLeading()`, `stripTrailing()` | Unicode-aware whitespace removal (unlike `trim()` which removes `<= ' '`). |
| `repeat(int count)` | Returns repeated text; negative count throws `IllegalArgumentException`. |
| `indent(int n)` | Adjusts indentation and normalizes line endings; does not modify original. |
| `join(CharSequence delimiter, CharSequence... elements)` / `join(delimiter, Iterable)` | Static method joining elements with delimiter. |
| `format(String format, Object... args)` | Static formatting with `%` placeholders; invalid format can throw runtime exceptions. |
| `valueOf(...)`, `toCharArray()`, `getBytes()` | Conversions; `toCharArray()` returns a new array copy. |
| `equalsIgnoreCase(String)` | Case-insensitive logical equality; `null` argument returns `false`. |
| `compareTo(String)` / `compareToIgnoreCase(String)` | Lexicographic comparison returning negative, zero, or positive. |
| `lines()`, `chars()`, `codePoints()` | Stream-based views over text characters/lines. |
| `translateEscapes()` | Translates escape sequences in text blocks/strings. |

#### Text Blocks (`"""`)
* **Syntax:** Opening `"""` followed by optional whitespace and a line break; closing `"""`.
* **Content rules:**
  * Implicit newlines are preserved.
  * Common incidental indentation is removed based on the least-indented line and closing delimiter position.
  * `\` at end of a line suppresses the newline; `"""` cannot appear unescaped inside.
  * Text blocks are still immutable `String` objects and live in the String pool when constant.
* **`formatted(Object... args)`:** Convenience method equivalent to `String.format(this, args)`.
* **Trailing whitespace:** Stripped on each line unless escaped with `\s`.

#### `StringBuilder` Mutating API
| Method | Behavior / Trap |
| :--- | :--- |
| `append(...)` | Mutates and returns `this`; accepts primitives, `char[]`, objects, etc. |
| `insert(int offset, ...)` | Inserts at valid index `0..length()`; invalid index throws `StringIndexOutOfBoundsException`. |
| `delete(int start, int end)` | Removes range `[start, end)`; returns `StringBuilder`; invalid bounds throw `StringIndexOutOfBoundsException`. |
| `deleteCharAt(int index)` | Removes one character; invalid index throws `StringIndexOutOfBoundsException`. |
| `replace(int start, int end, String str)` | Replaces `[start, end)` with `str`; invalid bounds throw. |
| `reverse()` | Reverses characters in place; returns `this`. |
| `setLength(int newLength)` | Truncates or appends `'\0'` characters; negative length throws `StringIndexOutOfBoundsException`. |
| `length()` / `capacity()` | `length()` is current characters; `capacity()` is allocated buffer size. |
| `substring(...)` / `toString()` | `substring()` returns a new `String`; does not mutate builder. |

* **`StringBuilder` vs. `StringBuffer`:** `StringBuilder` is not thread-safe but faster; `StringBuffer` methods are synchronized.
* **Chaining:** Most `StringBuilder` mutators return `this`, enabling chained calls.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `sb.substring(sb.indexOf("a"), sb.indexOf("al"))` on `"animals"` | **Valid output:** `"anim"` | `substring(0, 4)`; `sb` remains `"animals"` |
| `str.indexOf('a')` | **Valid output:** `int` | `String` defines `indexOf(int ch)`; `'a'` widens to `int` |
| `sb.indexOf('a')` | **Compiler Error** | `StringBuilder` only accepts `String` in `indexOf()` |
| `str.length` (missing parentheses) | **Compiler Error** | `length()` is a method, not a field |
| `str == sb` | **Compiler Error** | Incomparable types (`String` and `StringBuilder`) |
| `str.equals(sb)` | **Valid output:** `false` | Compiles because parameter is `Object`; types differ |
| `"animals".substring(7)` | **Valid output:** `""` | `beginIndex == length()` returns empty string |
| `"animals".substring(3, 3)` | **Valid output:** `""` | `beginIndex == endIndex` within bounds returns `""` |
| `"animals".charAt(7)` or `charAt(-1)` | **Runtime Exception** | `StringIndexOutOfBoundsException` |
| `"animals".substring(3, 2)` or `substring(0, 8)` | **Runtime Exception** | `StringIndexOutOfBoundsException` |
| `"abc".replace('a', 'x')` | **Valid output:** `"xbc"` | Returns new `String`; original unchanged. |
| `"abc".repeat(-1)` | **Runtime Exception** | `IllegalArgumentException` |
| `sb.delete(0, 99)` | **Runtime Exception** | `StringIndexOutOfBoundsException` |
| `sb.insert(99, "x")` | **Runtime Exception** | `StringIndexOutOfBoundsException` |
| `sb.setLength(-1)` | **Runtime Exception** | `StringIndexOutOfBoundsException` |
| `sb instanceof String` | **Compiler Error** | Incompatible/inconvertible types for `instanceof`? `StringBuilder` and `String` are unrelated final classes; compiler rejects. |
| `"abc".formatted()` with missing arguments | **Runtime Exception** | Missing format argument (`MissingFormatArgumentException`). |
| Calling `equals()`, `length()`, etc. on `null` | **Runtime Exception** | `NullPointerException` |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Shared Methods on `StringBuilder` (Non-Mutating `substring()`)
```java
public class SharedMethodsExample {
    public static void main(String[] args) {
        StringBuilder animalBuilder = new StringBuilder("animals");
        String extracted = animalBuilder.substring(
            animalBuilder.indexOf("a"),
            animalBuilder.indexOf("al")
        );
        int totalLength = animalBuilder.length();
        char lastChar = animalBuilder.charAt(6);

        // substring() returns a new String and does not mutate animalBuilder
        System.out.println(extracted + " " + totalLength + " " + lastChar); // anim 7 s
        System.out.println(animalBuilder);                                 // animals
    }
}
```

#### 2. Pool vs. Heap Equality (`==` and `equals()`)
```java
public class EqualityExample {
    public static void main(String[] args) {
        var literal = "Java";
        var folded = "Ja" + "va";           // Compile-time constant folded to pooled "Java"
        var trimmed = " Java".trim();       // Runtime transform creates distinct heap String
        var explicitNew = new String("Java");
        var builderOne = new StringBuilder("Java");
        var builderTwo = new StringBuilder("Java");

        System.out.println(literal == folded);                            // true
        System.out.println(literal == trimmed);                           // false
        System.out.println(literal == explicitNew);                       // false
        System.out.println(literal.equals(trimmed) && literal.equals(explicitNew)); // true
        System.out.println(builderOne == builderTwo);                     // false
        System.out.println(builderOne.equals(builderTwo));                // false (Object.equals)
        System.out.println(builderOne.toString().equals(literal));        // true
        System.out.println(builderOne.compareTo(builderTwo) == 0);        // true (Java 11+)
        System.out.println(literal.equals(builderOne));                   // false
    }
}
```

---

### B. Edge Cases & Subtle Mechanics

```java
public class BoundaryAndPoolEdgeCases {
    public static void main(String[] args) {
        String word = "animals"; // length 7, indices 0..6

        // Valid empty-string boundaries
        System.out.println(word.substring(7).isEmpty());    // true
        System.out.println(word.substring(3, 3).isEmpty()); // true

        // No-match returns -1 (never throws); negative fromIndex starts at 0
        System.out.println(word.indexOf("z"));              // -1
        System.out.println(word.indexOf('a', -5));          // 0 (char widens to int on String)

        // No-op trim() and substring(0) reuse the existing reference
        System.out.println(word == word.trim());            // true
        System.out.println(word == word.substring(0));      // true

        // intern() returns the pooled reference
        String fromHeap = new String("animals");
        System.out.println(word == fromHeap);               // false
        System.out.println(word == fromHeap.intern());      // true

        // Java 21 String.indexOf range overloads
        System.out.println(word.indexOf('a', 1, 7));        // 4
        System.out.println(word.indexOf("al", 0, 5));       // -1 (endIndex is exclusive)
    }
}
```

---

### C. Compiler Errors & Runtime Traps

```java
public class StringAndBuilderTraps {
    public static void main(String[] args) {
        String text = "Java";
        StringBuilder builder = new StringBuilder("Java");

        // int len = text.length;             // DOES NOT COMPILE: length() is a method, not a field
        // int idx = builder.indexOf('a');    // DOES NOT COMPILE: StringBuilder.indexOf() requires String, not char
        // boolean bad = (text == builder);   // DOES NOT COMPILE: incomparable types: String and StringBuilder

        // Runtime exceptions (compile cleanly)
        System.out.println(text.charAt(4));       // Throws StringIndexOutOfBoundsException
        System.out.println(text.substring(3, 2)); // Throws StringIndexOutOfBoundsException
        System.out.println(text.substring(0, 5)); // Throws StringIndexOutOfBoundsException

        String missing = null;
        System.out.println(missing.equals("Java")); // Throws NullPointerException
    }
}
```

---

### D. Extended String Operations and Text Blocks
```java
public class ExtendedStringDemo {
    public static void main(String[] args) {
        String text = "  OCP Java 21  ";

        System.out.println(text.strip());              // OCP Java 21
        System.out.println("ab".repeat(3));            // ababab
        System.out.println("A-B-C".replace("-", "+"));  // A+B+C
        System.out.println("banana".contains("nan"));   // true
        System.out.println("OCP".startsWith("OC"));      // true
        System.out.println(String.join(" | ", "A", "B", "C")); // A | B | C
        System.out.println(String.format("%s %d", "Score", 90)); // Score 90

        String block = """
                Line 1
                Line 2
                """;
        System.out.print(block); // Line 1%nLine 2 (with newline)

        String template = """
                Hello %s!
                """;
        System.out.print(template.formatted("OCP")); // Hello OCP!
    }
}
```

### E. Extended StringBuilder Map Operations
```java
public class StringBuilderOpsDemo {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("abcdef");

        sb.append("-xyz");             // abcdef-xyz
        sb.insert(0, ">>");            // >>abcdef-xyz
        sb.delete(2, 3);               // removes index 2 ('a') -> ">>bcdef-xyz"
        sb.replace(0, 2, "START");     // STARTbcdef-xyz
        sb.reverse();                  // zyx-fedcbTRATS
        sb.deleteCharAt(0);            // yx-fedcbTRATS

        System.out.println(sb);
        System.out.println(sb.length() + ":" + sb.capacity()); // length vs capacity
        System.out.println(sb.substring(0, 2)); // yx (new String; sb unchanged)
    }
}
```

### F. String / StringBuilder Choice and Trap Examples
```java
public class StringChoiceDemo {
    public static void main(String[] args) {
        StringBuilder result = new StringBuilder();
        for (int i = 0; i < 3; i++) {
            result.append(i).append(",");
        }
        System.out.println(result); // 0,1,2,

        // Text block trailing whitespace handling
        String escaped = """
                a\s
                b
                """;
        System.out.println(escaped.length()); // includes preserved trailing space
    }
}
```