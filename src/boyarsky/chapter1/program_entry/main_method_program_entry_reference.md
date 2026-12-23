# Main Method & Program Entry (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Canonical Signature & Required Elements
* **Canonical signature:** `public static void main(String[] args)`
* **Entry point rule:** The JVM begins program execution at a valid `main()` method.
* **Required elements:**
  * **Access modifier:** Must be `public` (grants JVM full access from outside the class).
  * **Non-access modifier:** Must be `static` (allows JVM to invoke it without instantiating the class).
  * **Return type:** Must be `void` (cannot return a value such as `int`).
  * **Method name:** Must be exactly `main` (case-sensitive).
  * **Parameter type:** Must accept a `String` array (`String[]`).

### B. Valid Variations & Optional Modifiers
* **Parameter name:** Only the parameter *type* matters (`String[]`), not the identifier name. `args`, `options`, `fish`, or any valid Java identifier compiles and runs identically.
* **Optional specifiers:** `final` is valid and redundant (e.g., `public static final void main(String[] args)`).
* **Modifier order:** Optional specifiers and `static` may be reordered before the return type (e.g., `public final static void main(String[] args)` or `final public static void main(String[] args)`).
* **Return type placement rule:** All access modifiers (`public`) and optional specifiers (`static`, `final`) **must** appear before the return type (`void`).

### C. File & Class Rules for Entry-Point Classes
* Each `.java` file can contain **at most one `public` class**.
* The filename **must match** the `public` class name, including case, with a `.java` extension.
* If the class is run as the program entry point, it must define a valid `main()` method.

### D. Command-Line Arguments (`String[] args`)
* Syntax: `java NameOfClass firstArgument secondArgument`
* **Zero-based indexing:** Arguments passed after the class name start at index `0` (`args[0]` is `"firstArgument"`, `args[1]` is `"secondArgument"`).
* **Class name excluded:** The class name itself is **never** stored in `args`.
* **Missing argument trap:** Accessing an index that was not passed on the command line **compiles cleanly** but throws an **`ArrayIndexOutOfBoundsException` at runtime**.

---

## 2. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Declaration / Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `public static void main(String[] args)` | **Valid Entry Point** | Canonical JVM entry-point signature. |
| `public static final void main(String[] options)` | **Valid Entry Point** | `final` is permitted/redundant; parameter name is arbitrary. |
| `final static public void main(String[] args)` | **Valid Entry Point** | Valid modifier reordering before return type `void`. |
| `static void main(String[] args)` | **Compiles / Not an Entry Point** | Valid package-private method, but JVM requires `public`. |
| `public void main(String[] args)` | **Compiles / Not an Entry Point** | Valid instance method, but JVM requires `static`. |
| `public static int main(String[] args) { return 0; }` | **Compiles / Not an Entry Point** | Valid method returning `int`, but JVM requires `void`. |
| `void public static main(String[] args)` | **Compiler Error** | Access/optional modifiers cannot appear after return type. |
| `public static void final main(String[] args)` | **Compiler Error** | `final` cannot appear after return type. |
| `default static void main(String[] args)` | **Compiler Error** | `default` is not a valid method access modifier. |
| `java ZooArgs Bronx Zoo` reading `args[0]` and `args[1]` | **Valid Output** | Prints `Bronx` then `Zoo` (class name excluded). |
| `java ZooArgs Bronx` reading `args[1]` | **Runtime Exception** | Throws `ArrayIndexOutOfBoundsException` (index 1 missing). |

---

## 3. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### Canonical `main()` Signature
```java
public class CanonicalMain {
    public static void main(String[] args) {
        System.out.println("Entry point executed.");
    }
}
```

#### Valid Alternate Signatures (Optional `final`, Reordered Modifiers, Renamed Parameter)
```java
public class AlternateMain {
    public static final void main(String[] options) {
        System.out.println("Valid entry point with final modifier and renamed parameter.");
    }
}

class ReorderedModifiersMain {
    final static public void main(String[] commandLineValues) {
        System.out.println("Valid modifier order before void return type.");
    }
}
```

#### Accessing Command-Line Arguments
Run with: `java ZooArgs Bronx Zoo`
```java
public class ZooArgs {
    public static void main(String[] args) {
        System.out.println(args[0]); // Bronx (class name is NOT at index 0)
        System.out.println(args[1]); // Zoo
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### Valid Syntax That Fails as a JVM Entry Point
```java
class NotEntryPoints {
    // Compiles, but missing 'public' — JVM cannot use as entry point
    static void main(String[] args) {}
}

class InstanceMain {
    // Compiles, but missing 'static' — JVM cannot use as entry point
    public void main(String[] args) {}
}

class NonVoidMain {
    // Compiles, but return type must be 'void' — JVM cannot use as entry point
    public static int main(String[] args) {
        return 0;
    }
}
```

#### Invalid Method Signatures (Compiler Errors)
```java
public class InvalidMainSignatures {
    // void public static main(String[] args) {}     // DOES NOT COMPILE: modifiers must precede return type
    // public static void final main(String[] args) {} // DOES NOT COMPILE: optional specifier after return type
    // default static void main(String[] args) {}      // DOES NOT COMPILE: 'default' is not a valid access modifier
}
```

#### Missing Command-Line Argument (Runtime Trap)
Run with: `java MissingArgTrap` (no arguments passed)
```java
public class MissingArgTrap {
    public static void main(String[] args) {
        System.out.println(args[0]); // Compiles; throws ArrayIndexOutOfBoundsException at runtime
    }
}
```