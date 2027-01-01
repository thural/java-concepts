# Understanding Exceptions (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: `Throwable` hierarchy, checked versus unchecked exceptions, `throw` and `throws`, propagation, chaining, and custom exception types.

---

## 1. Core Concepts & Exam Rules

### A. `Throwable` Hierarchy and Categories

```text
Object -> Throwable
           ├── Error                    (unchecked)
           └── Exception
                 ├── RuntimeException     (unchecked)
                 └── other subclasses     (checked)
```

* **Unchecked exceptions:** `RuntimeException` and its subclasses, plus `Error` and its subclasses. The compiler does not require catching or declaring them.
* **Checked exceptions:** Subclasses of `Exception` that do **not** extend `RuntimeException` (for example `IOException`, `SQLException`, `InterruptedException`, `ParseException`, `ClassNotFoundException`). They must be caught or declared.
* **`Exception` is not the top of all errors:** `Error` sits beside `Exception` under `Throwable`. `catch (Exception e)` does not catch `AssertionError`, `StackOverflowError`, or other `Error` types.
* **`Throwable`** is the only type that can be caught or thrown. You cannot throw or catch arbitrary objects, and generic exception parameters are not allowed (for example, `catch (T e)` is illegal).
* **`Error`** generally represents serious JVM/resource problems rather than recoverable application conditions. Common exam examples: `AssertionError`, `ExceptionInInitializerError`, `StackOverflowError`, `NoClassDefFoundError`, `OutOfMemoryError`.
* **Checked/“handle or declare” rule:** Any checked exception that can escape a method must be handled with `try`/`catch` (or try-with-resources) or listed in the method’s `throws` clause.

### B. `throw` versus `throws`
| Feature | `throw` | `throws` |
| :--- | :--- | :--- |
| What it is | A statement inside a method/block | Part of a method or constructor declaration |
| Operand | One `Throwable` instance/expression | Comma-separated list of exception classes |
| Purpose | Actually raises the exception | Tells callers which checked exceptions may escape |
| Checked rule | Checked exception must be caught or declared by the enclosing method | Callers must catch or declare the listed checked exceptions |

* `throw new IOException();` compiles only if the enclosing method catches `IOException` or declares `throws IOException`.
* `throws IOException, SQLException` is valid; methods can declare multiple checked exceptions.
* **`throw` requires a `Throwable` expression:** `throw new String("x");` does not compile. A variable of type `Throwable` or a subclass is required.
* **`throw null;`** compiles because `null` is assignable to `Throwable`; at runtime it throws `NullPointerException`.
* Declaring unchecked exceptions in `throws` is legal but usually unnecessary: `void m() throws RuntimeException` compiles.
* A method with `throws` only declares a possibility; it does not require the method to throw that exception on every path.
* Constructors can declare `throws` just like methods. Static initializers cannot declare checked exceptions; uncaught checked exceptions inside a static initializer cause a compiler error.
* `main` can declare `throws Exception`; if an uncaught exception escapes `main`, the JVM prints a stack trace and the program terminates.

### C. Propagation and Catching Rules
* Exceptions propagate up the call stack until a matching `catch` block handles them. If no matching handler exists, the current thread terminates and prints a stack trace (often ending the program).
* A `catch` parameter matches the thrown object’s class or any superclass of it.
* `try` must be followed by at least one `catch`, by `finally`, or by a try-with-resources header. A standalone `try { }` does not compile.
* **Catch order:** Catch subclasses before superclasses. A later `catch` for a superclass after a subclass of it is unreachable and causes a compiler error.
* **Multi-catch alternatives must be disjoint:** `catch (IOException | SQLException e)` is valid; `catch (IOException | Exception e)` does not compile because one class is a subclass of the other. The multi-catch parameter is implicitly `final`.
* **Unreachable checked catch:** The compiler rejects catching a specific checked exception that the `try` body cannot throw, even if the code would compile elsewhere. `catch (Exception e)`, `catch (RuntimeException e)`, and `catch (Throwable e)` are allowed because unchecked subclasses could occur.
* **Precise rethrow:** A `catch` parameter that is effectively final can be rethrown, and the compiler analyzes the actual exception types the `try` can throw to determine the method’s checked obligation.

### D. `Throwable` Methods, Chaining, and Suppression
| Method | Behavior |
| :--- | :--- |
| `getMessage()` | Returns the detail message, or `null` if none. |
| `getLocalizedMessage()` | Returns localized message; defaults to `getMessage()`. |
| `toString()` | Class name plus detail message when present. |
| `printStackTrace()` | Prints the exception and cause/suppressed stack traces to `System.err` by default. |
| `getCause()` | Returns the wrapped cause, or `null` if none or self-referential. |
| `initCause(Throwable)` | Sets the cause if it was not set; throws `IllegalStateException` if already initialized. |
| `getStackTrace()` | Returns the stack-trace elements as an array. |
| `getSuppressed()` | Returns exceptions suppressed by try-with-resources. |
| `addSuppressed(Throwable)` | Adds a suppressed exception (used by runtime and custom code). |

* Common constructors on exception classes include `()`, `(String message)`, `(String message, Throwable cause)`, and `(Throwable cause)`.
* Exception chaining preserves the original failure: `throw new IllegalStateException("load failed", ioException);`. The wrapper’s `getCause()` returns the `IOException`.
* A cause can also be set once with `initCause` when using the message-only constructor. Suppressed exceptions are distinct from causes.
* Calling `getCause()` on an exception whose cause is itself returns `null` (self-cause is prohibited).

### E. Custom Exceptions and Method Contracts
* Create a **checked** custom exception by extending `Exception`; create an **unchecked** custom exception by extending `RuntimeException` (extending `Error` is unusual).
* Constructors are not inherited, so define the constructors needed by callers. A typical custom checked exception provides `(String message)` and `(String message, Throwable cause)` constructors that call `super(...)`.
* Throwing a custom checked exception requires handling or declaring it exactly like any other checked exception.
* **Overriding method `throws` rules:**
  * An overriding method may declare the same checked exceptions, fewer checked exceptions, or narrower subclasses.
  * It cannot declare a broader checked exception or a new checked exception not allowed by the overridden method.
  * If the overridden method declares no checked exceptions, the overriding method cannot declare any checked exceptions.
  * Unchecked exceptions (`RuntimeException` and `Error`) are not restricted by the `throws` clause.
* Interface implementation methods follow the same override rules for `throws`. Implementing a functional interface method with a lambda that throws a checked exception is not allowed unless the functional interface’s abstract method declares that exception.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `void m() { throw new IOException(); }` | **Compiler Error** | Checked exception is neither caught nor declared. |
| `void m() throws IOException { throw new IOException(); }` | **Valid (compiles)** | Declares the checked exception. |
| `void m() { throw new IllegalArgumentException(); }` | **Valid (compiles)** | Unchecked exception; no declaration needed. |
| `throw null;` | **Runtime Exception** | `NullPointerException`. |
| `throw new String("x");` | **Compiler Error** | Only a `Throwable` can be thrown. |
| `try { } catch (IOException e) { }` | **Compiler Error** | `IOException` is never thrown by the `try` body. |
| `try { } catch (Exception e) { }` | **Valid (compiles): no exception** | `Exception` catch is allowed; empty `try` completes normally. |
| `try { } catch (RuntimeException e) { }` | **Valid (compiles): no exception** | Unchecked catch is allowed even if not thrown. |
| `try { Integer.parseInt("x"); } catch (IOException e) { }` | **Compiler Error** | `parseInt` does not throw checked `IOException`. |
| `try { throw new IOException(); } catch (Exception e) { }` | **Valid (compiles)** | `Exception` is a superclass of `IOException`. |
| `try { } catch (Exception e) { } catch (IOException e) { }` | **Compiler Error** | Second catch is unreachable/already caught. |
| `catch (IOException \| Exception e)` | **Compiler Error** | Multi-catch alternatives are related by subclassing. |
| `catch (IOException \| SQLException e)` | **Valid (compiles)** | Disjoint checked exception types. |
| Multi-catch parameter reassigned | **Compiler Error** | Multi-catch parameter is implicitly `final`. |
| Single-catch parameter reassigned | **Valid (compiles)** | Single-catch parameter is not implicitly `final`. |
| `var ex = new RuntimeException("x"); ex.getCause();` | **Valid output:** `null` | No cause supplied. |
| `new RuntimeException("outer", cause).getCause()` | **Valid output:** `cause` | Cause is preserved. |
| `new RuntimeException("outer", cause).initCause(other)` | **Runtime Exception** | `IllegalStateException`; cause already initialized. |
| `System.out.println(new Exception("boom").getMessage())` | **Valid output:** `boom` | Detail message returned. |
| `new Error("fatal")` thrown without handling | **Valid (compiles)** | `Error` is unchecked. |
| `static { throw new IOException(); }` | **Compiler Error** | Static initializer cannot declare `throws`; checked exception is unreported. |
| Parent `m() throws IOException`; child overrides `m() throws Exception` | **Compiler Error** | Overriding method broadens checked exception. |
| Parent `m() throws IOException`; child overrides `m() throws FileNotFoundException` | **Valid (compiles)** | Narrower checked exception is allowed. |
| Parent `m()` declares no checked exception; child throws unchecked | **Valid (compiles)** | Unchecked exceptions are unrestricted. |
| `new IllegalArgumentException("bad")` thrown in method with no `throws` | **Valid (compiles)** | Runtime exception propagates without declaration. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Checked versus Unchecked Propagation
```java
public class ExceptionCategoriesDemo {
    static void mayThrowChecked() throws Exception {
        throw new Exception("checked failure");
    }

    static void mayThrowUnchecked() {
        throw new IllegalStateException("unchecked failure");
    }

    public static void main(String[] args) {
        try {
            mayThrowChecked();
        } catch (Exception e) {
            System.out.println("handled: " + e.getMessage()); // handled: checked failure
        }

        try {
            mayThrowUnchecked();
        } catch (RuntimeException e) {
            System.out.println("handled: " + e.getMessage()); // handled: unchecked failure
        }
    }
}
```

### B. `throw`, `throws`, and a Custom Checked Exception
```java
class InvalidScoreException extends Exception {
    InvalidScoreException(String message) {
        super(message);
    }

    InvalidScoreException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class CustomExceptionDemo {
    static void validate(int score) throws InvalidScoreException {
        if (score < 0 || score > 100) {
            throw new InvalidScoreException("Invalid score: " + score);
        }
        System.out.println("valid score: " + score);
    }

    public static void main(String[] args) {
        try {
            validate(95);  // valid score: 95
            validate(120);
        } catch (InvalidScoreException e) {
            System.out.println(e.getMessage()); // Invalid score: 120
        }
    }
}
```

### C. Exception Chaining and Cause Inspection
```java
public class ExceptionChainingDemo {
    static void load() {
        try {
            Integer.parseInt("not-a-number");
        } catch (NumberFormatException e) {
            throw new IllegalStateException("Could not load configuration", e);
        }
    }

    public static void main(String[] args) {
        try {
            load();
        } catch (IllegalStateException e) {
            System.out.println(e.getMessage()); // Could not load configuration
            System.out.println(e.getCause().getClass().getSimpleName()); // NumberFormatException
            System.out.println(e.getCause().getMessage()); // For input string: "not-a-number"
        }
    }
}
```

### D. Catch Ordering and Multi-Catch
```java
import java.io.IOException;
import java.sql.SQLException;

public class MultiCatchDemo {
    static void risky(boolean useIo) throws IOException, SQLException {
        if (useIo) {
            throw new IOException("io");
        }
        throw new SQLException("db");
    }

    public static void main(String[] args) {
        for (boolean useIo : new boolean[] { true, false }) {
            try {
                risky(useIo);
            } catch (IOException | SQLException e) {
                System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
            }
        }
        // Output:
        // IOException: io
        // SQLException: db

        // Later superclass catch after subclass catch would not compile:
        // try { ... } catch (IOException e) { } catch (Exception e) { }

        // Related alternatives in one multi-catch do not compile:
        // catch (IOException | Exception e) { }
    }
}
```

### E. Overriding `throws` Restrictions and Precise Rethrow
```java
import java.io.FileNotFoundException;
import java.io.IOException;

class Parent {
    void work() throws IOException {
        throw new IOException("parent");
    }
}

class Child extends Parent {
    @Override
    void work() throws FileNotFoundException { // narrower allowed
        throw new FileNotFoundException("child");
    }
}

public class ThrowsOverrideDemo {
    static void rethrow() throws IOException {
        try {
            throw new FileNotFoundException("missing");
        } catch (Exception e) {
            throw e; // precise rethrow: compiler sees only IOException subtypes here
        }
    }

    public static void main(String[] args) {
        try {
            new Child().work();
        } catch (IOException e) {
            System.out.println(e.getMessage()); // child
        }

        try {
            rethrow();
        } catch (IOException e) {
            System.out.println(e.getMessage()); // missing
        }

        class BadChild extends Parent {
            // @Override void work() throws Exception { } // DOES NOT COMPILE: broader checked exception
        }
    }
}
```
