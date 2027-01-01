# Handling Exceptions (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: `try`/`catch`/`finally` execution flow, catch ordering, multi-catch, propagation, rethrow analysis, overriding `throws` contracts, and finally traps.

---

## 1. Core Concepts & Exam Rules

### A. `try`, `catch`, and `finally` Execution Flow
* A `try` block must be followed by at least one `catch` or by `finally` (or use a try-with-resources header, which may also add `catch`/`finally`).
* **Syntax forms:**
  ```java
  try { ... } catch (ExceptionType e) { ... }
  try { ... } finally { ... }
  try { ... } catch (ExceptionType e) { ... } finally { ... }
  ```
* Only one `finally` block is allowed per `try`; zero or more `catch` blocks are allowed.
* Execution order:
  1. The `try` body runs until completion or an exception.
  2. If an exception matches a `catch`, that catch body runs.
  3. `finally` runs afterward whether the `try`/`catch` completed normally, threw an exception, executed `return`, `break`, or `continue`.
* `finally` does **not** run if the JVM process terminates via `System.exit(...)` or crashes; under normal control flow it is guaranteed.
* If no exception occurs, `catch` blocks are skipped and `finally` still runs.
* If a catch block throws a new exception, `finally` still runs before that new exception propagates.
* A `catch` block can be empty, but silently swallowing exceptions is usually poor practice.

### B. Catch Matching, Ordering, and Multi-Catch
* A catch parameter matches the thrown object if it is the same type or a supertype.
* **Order matters:** list more specific exception types before more general types.
  * Valid: `catch (IOException e) { } catch (Exception e) { }`
  * Compiler error: `catch (Exception e) { } catch (IOException e) { }` — second catch is unreachable/already caught.
* **Unreachable checked catch:** `try { } catch (IOException e) { }` does not compile because the empty try cannot throw `IOException`. Catching `Exception`, `RuntimeException`, `Error`, or `Throwable` is permitted even if the try does not explicitly throw one.
* **Multi-catch syntax:** `catch (IOException | SQLException e) { ... }`
  * Alternatives must not be related by inheritance (subclass/superclass) in either direction.
  * The catch parameter is implicitly `final`; you cannot assign a new value to `e`.
  * Its static type is effectively the least upper bound of the alternatives, so only methods available on all alternatives can be called.
  * Multi-catch still gives separate handling for two independent exception types in one block.
* Single-catch parameters are ordinary variables and can be reassigned unless declared `final`. Reassignment affects precise-rethrow analysis.
* Catching `Exception` catches checked exceptions and runtime exceptions, but not `Error`. Catch `Throwable` only when intentionally handling errors too.

### C. Checked Propagation, `throws`, and Overriding Contracts
* Checked exceptions must be handled at the point they occur or declared with `throws` so the caller must handle them.
* If a method calls another method that declares a checked exception, the caller must either catch it or declare it in its own `throws` clause.
* `main` may declare `throws Exception`; otherwise an escaping checked exception causes a compiler error.
* **Overriding method rule:** An overriding method may declare:
  * the same checked exceptions,
  * fewer checked exceptions,
  * checked exceptions that are subtypes of those declared by the overridden method.
  * It may **not** declare a broader supertype or a brand-new checked exception.
* If the overridden method declares no checked exceptions, the overriding method must declare none. Unchecked exceptions can always be thrown and declared regardless of the parent method.
* A method that declares `throws IOException` can still be overridden by a method with no `throws` clause because declaring fewer exceptions is legal.
* Constructors are not overridden, but they can declare `throws` and their callers must handle/declare those checked exceptions.

### D. Precise Rethrow Analysis (Java 7+)
* When a `catch (Exception e)` parameter is **effectively final** and not reassigned, `throw e;` rethrows only the exception types the compiler determines the `try` body can actually throw.
* Example:
  ```java
  void load() throws IOException {
      try {
          throw new FileNotFoundException();
      } catch (Exception e) {
          throw e; // Compiles: compiler knows only IOException subtypes can reach here
      }
  }
  ```
* If the catch parameter is reassigned, or if the try body could throw other checked exceptions, the inferred type widens; the method may then need to declare the broader checked exception (or it fails to compile).
* This precision applies to a single catch parameter. Multi-catch parameters are final but their type is the union/LUB of the alternatives, which may be broader.

### E. `finally` Traps and Return Behavior
* **Exception in `finally` replaces the original exception:** If the `try` throws `IllegalStateException` and `finally` throws `IllegalArgumentException`, the caller sees only the `IllegalArgumentException`; the original is lost (not automatically suppressed).
* **`return` in `finally` discards a pending exception or earlier return:** This is legal Java but a serious bug source because it silently hides failures.
* **Earlier `return` overrides in `finally`:** `try { return 1; } finally { return 2; }` returns `2`.
* **Changing a local variable in `finally` does not change an already-evaluated return value:**
  ```java
  int x = 1;
  try { return x; } finally { x = 2; }
  ```
  This returns `1` because the return expression was evaluated before `finally` ran.
* A `finally` block cannot reference a variable declared only inside the `try` or `catch` block because block scope applies.
* `break`, `continue`, and `return` still execute `finally` before transferring control.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `try { }` with no catch/finally | **Compiler Error** | `try` requires a catch, finally, or resource clause. |
| `finally { }` without `try` | **Compiler Error** | `finally` cannot stand alone. |
| `try { } catch (IOException e) { }` | **Compiler Error** | Specific checked exception never thrown in try body. |
| `try { } catch (Exception e) { }` | **Valid (compiles): no exception** | Exception catch is allowed; no throw occurs. |
| `try { throw new IOException(); } catch (Exception e) { }` | **Valid (compiles)** | `Exception` is a supertype of `IOException`. |
| `catch (Exception e)` before `catch (IOException e)` | **Compiler Error** | `IOException` catch is unreachable/already caught. |
| `try { throw new IOException(); } catch (IOException e) { } catch (Exception e) { }` | **Valid (compiles)** | Specific type comes before general type. |
| `catch (IOException \| SQLException e)` | **Valid (compiles)** | Disjoint alternatives. |
| `catch (IOException \| Exception e)` | **Compiler Error** | Multi-catch alternatives cannot be related by subclassing. |
| `catch (IllegalArgumentException \| IllegalStateException e) { e = null; }` | **Compiler Error** | Multi-catch parameter is implicitly final. |
| `catch (IllegalArgumentException e) { e = null; }` | **Valid (compiles)** | Single-catch parameter is assignable. |
| `try { return 1; } finally { return 2; }` | **Valid output:** `2` | `finally` return overrides the try return. |
| `try { throw new IllegalStateException(); } finally { return 3; }` | **Valid output:** `3` | `finally` return suppresses the exception. |
| `try { throw new IllegalStateException("try"); } finally { throw new IllegalArgumentException("finally"); }` | **Runtime Exception** | Caller sees `IllegalArgumentException: finally`; original exception is lost. |
| `int x = 1; try { return x; } finally { x = 2; }` | **Valid output:** `1` | Return value evaluated before `finally` changes local variable. |
| `try` prints `try`, throws; `catch` prints `catch`; `finally` prints `finally` | **Valid output:** `try`, `catch`, `finally` in order | Catch runs before finally. |
| `try` completes normally; `catch` skipped; `finally` runs | **Valid** | `finally` always runs on normal completion. |
| `System.exit(0)` inside `try` | **Valid; `finally` not executed** | JVM terminates before finally. |
| Parent `m()` declares no checked exception; child `m() throws IOException` | **Compiler Error** | Overriding method adds a checked exception. |
| Parent `m() throws IOException`; child `m() throws FileNotFoundException` | **Valid (compiles)** | Narrower checked exception is allowed. |
| Parent `m() throws IOException`; child `m()` declares none | **Valid (compiles)** | Fewer checked exceptions are allowed. |
| Parent `m() throws IOException`; child `m() throws Exception` | **Compiler Error** | Broader checked exception is not allowed. |
| Parent `m()` declares none; child `m() throws RuntimeException` | **Valid (compiles)** | Unchecked exceptions are unrestricted. |
| `void rethrow() throws IOException { try { throw new FileNotFoundException(); } catch (Exception e) { throw e; } }` | **Valid (compiles)** | Precise rethrow narrows to IOException. |
| Same as above but `e = new Exception(); throw e;` | **Compiler Error** | Reassignment disables precision; `Exception` is not declared/allowed by method contract. |
| Catch checked exception from `Integer.parseInt("x")` as `IOException` | **Compiler Error** | Try body cannot throw `IOException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Basic `try`/`catch`/`finally` Flow
```java
public class TryCatchFinallyDemo {
    static void run(boolean fail) {
        try {
            System.out.println("try");
            if (fail) {
                throw new IllegalStateException("problem");
            }
            System.out.println("try normal");
        } catch (IllegalStateException e) {
            System.out.println("catch: " + e.getMessage());
        } finally {
            System.out.println("finally");
        }
    }

    public static void main(String[] args) {
        run(false);
        // Output:
        // try
        // try normal
        // finally

        System.out.println("---");
        run(true);
        // Output:
        // try
        // catch: problem
        // finally
    }
}
```

### B. Catch Ordering and Multi-Catch
```java
import java.io.FileNotFoundException;
import java.io.IOException;
import java.sql.SQLException;

public class CatchOrderingDemo {
    static void fail(String kind) throws IOException, SQLException {
        if (kind.equals("file")) {
            throw new FileNotFoundException("file missing");
        }
        if (kind.equals("sql")) {
            throw new SQLException("database down");
        }
    }

    public static void main(String[] args) {
        try {
            fail("file");
        } catch (FileNotFoundException e) {
            System.out.println("specific: " + e.getMessage()); // specific: file missing
        } catch (IOException e) {
            System.out.println("general IO");
        } catch (SQLException e) {
            System.out.println("sql");
        }

        for (String kind : new String[] { "file", "sql" }) {
            try {
                fail(kind);
            } catch (IOException | SQLException e) {
                System.out.println(e.getClass().getSimpleName());
            }
        }
        // Output:
        // FileNotFoundException
        // SQLException

        // DOES NOT COMPILE: superclass before subclass
        // try { fail("file"); } catch (IOException e) { } catch (FileNotFoundException e) { }

        // DOES NOT COMPILE: related multi-catch alternatives
        // catch (FileNotFoundException | IOException e) { }
    }
}
```

### C. `finally` Overrides Returns and Exceptions
```java
public class FinallyTrapsDemo {
    static int normalReturn() {
        try {
            return 1;
        } finally {
            System.out.println("finally runs before return");
        }
    }

    static int finallyReturnWins() {
        try {
            return 1;
        } finally {
            return 2;
        }
    }

    static int finallySwallowsException() {
        try {
            throw new IllegalStateException("try failure");
        } finally {
            return 3;
        }
    }

    static int localChangeDoesNotWin() {
        int x = 1;
        try {
            return x;
        } finally {
            x = 2;
        }
    }

    public static void main(String[] args) {
        System.out.println(normalReturn()); // finally runs before return
                                           // 1
        System.out.println(finallyReturnWins()); // 2
        System.out.println(finallySwallowsException()); // 3
        System.out.println(localChangeDoesNotWin()); // 1

        try {
            try {
                throw new IllegalStateException("original");
            } finally {
                throw new IllegalArgumentException("replacement");
            }
        } catch (Exception e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
            // IllegalArgumentException: replacement
        }
    }
}
```

### D. Overriding `throws` Rules and Precise Rethrow
```java
import java.io.FileNotFoundException;
import java.io.IOException;

class BaseTask {
    void execute() throws IOException {
        throw new IOException("base failed");
    }
}

class NarrowTask extends BaseTask {
    @Override
    void execute() throws FileNotFoundException {
        throw new FileNotFoundException("narrow failed");
    }
}

class NoThrowTask extends BaseTask {
    @Override
    void execute() {
        System.out.println("no checked exception");
    }
}

public class ThrowsContractDemo {
    static void preciseRethrow() throws IOException {
        try {
            throw new FileNotFoundException("missing");
        } catch (Exception e) {
            throw e; // valid precise rethrow
        }
    }

    public static void main(String[] args) {
        BaseTask task = new NarrowTask();
        try {
            task.execute();
        } catch (IOException e) {
            System.out.println(e.getMessage()); // narrow failed
        }

        new NoThrowTask().execute(); // no checked exception

        try {
            preciseRethrow();
        } catch (IOException e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
            // FileNotFoundException: missing
        }
    }
}
```

### E. Propagation Through Nested Methods
```java
import java.io.IOException;

public class PropagationDemo {
    static void levelThree() throws IOException {
        throw new IOException("from level 3");
    }

    static void levelTwo() throws IOException {
        levelThree();
    }

    static void levelOne() {
        try {
            levelTwo();
        } catch (IOException e) {
            System.out.println("caught in levelOne: " + e.getMessage());
            // caught in levelOne: from level 3
        }
    }

    public static void main(String[] args) {
        levelOne();
        System.out.println("main continues"); // main continues

        // Unhandled checked exception would not compile if called without try/throws:
        // levelTwo();
    }
}
```
