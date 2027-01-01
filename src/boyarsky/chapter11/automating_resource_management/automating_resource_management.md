# Automating Resource Management (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: try-with-resources, `AutoCloseable`/`Closeable`, resource scope and ordering, suppressed exceptions, and close-time traps.

---

## 1. Core Concepts & Exam Rules

### A. `AutoCloseable` and `Closeable`
* `java.lang.AutoCloseable` declares one method:
  ```java
  void close() throws Exception
  ```
* `java.io.Closeable` extends `AutoCloseable` and narrows its method to:
  ```java
  void close() throws IOException
  ```
* Any type implementing `AutoCloseable` (directly or indirectly) can be used as a try-with-resources resource.
* A custom resource class may implement `AutoCloseable` and narrow the `close()` declaration (for example, `public void close()` with no checked exception, or `throws IOException`).
* If a resource type does not implement `AutoCloseable`, using it in a try-with-resources header does not compile.
* A resource declaration’s type must be a subtype of `AutoCloseable`; an interface reference such as `AutoCloseable r = ...` is allowed, even though calling `r.close()` directly then requires handling `Exception`.

### B. Try-with-Resources Syntax and Lifecycle
* Basic form:
  ```java
  try (ResourceType r = expression) {
      // use r
  }
  ```
* Multiple resources are separated by semicolons; the trailing semicolon is optional:
  ```java
  try (Resource a = new Resource("a"); Resource b = new Resource("b")) {
      // both open
  }
  ```
* A try-with-resources statement may also have `catch` blocks and/or a `finally` block. A resource-only `try` does not need `catch` or `finally`.
* **Initialization order:** resources initialize from left to right.
* **Close order:** resources close in reverse declaration order (right to left), regardless of whether the body completes normally, throws, returns, or breaks.
* If a resource constructor fails after earlier resources were initialized, the already-initialized resources are closed.
* `close()` is called automatically once per successfully initialized resource; if the resource reference is `null`, no `close()` is invoked for it.
* Resources are closed **before** the statement’s `catch` or `finally` blocks run.
* If `close()` declares a checked exception (as `AutoCloseable.close()` does with `Exception`), the enclosing method must handle or declare it unless the concrete resource type narrows the declaration to no checked exception.
* The resource variable is in scope only inside the `try` block; it is not visible in `catch` or `finally` blocks.
* A variable declared in the resource header is implicitly `final`; assigning to it inside the `try` block does not compile.

### C. Java 9 Enhanced Try-with-Resources
* Java 9+ allows an **effectively final** existing variable to be used as a resource without redeclaring it:
  ```java
  Resource r = new Resource();
  try (r) {
      // use r
  }
  ```
* The variable must be effectively final: it must be initialized and never reassigned before or after the `try`. Reassigning it makes `try (r)` fail to compile.
* With Java 10+, `var` can declare the resource: `try (var r = new Resource()) { ... }`; the inferred type must be a subtype of `AutoCloseable`.
* Multiple existing variables can be listed: `try (a; b) { ... }` if both are effectively final and `AutoCloseable`.

### D. Suppressed Exceptions and Exception Precedence
* When the `try` body throws an exception **and** a resource’s `close()` also throws:
  * The body exception is the **primary** exception thrown.
  * The close exception is attached to the primary via `addSuppressed(...)`.
  * Inspect suppressed exceptions with `primary.getSuppressed()`.
* When the body completes normally and one or more `close()` calls throw:
  * The first close exception encountered (from the last resource that fails while closing) is the **primary** exception.
  * Later close exceptions are attached as suppressed exceptions to that primary exception.
* Multiple resource `close()` calls are still attempted even if an earlier close throws.
* Suppressed exceptions are **not** the same as causes: `getCause()` is for exception chaining; `getSuppressed()` is for additional exceptions that occurred during cleanup.
* If the body throws and no close method throws, the body exception propagates normally.
* If the body returns a value and `close()` throws, the return is discarded and the close exception propagates (unlike a `return` in a `finally` block, which would override it).

### E. Resource Design and Edge Cases
* `close()` should release resources and may be called by the JVM automatically; custom implementations should handle being closed safely.
* `close()` can be overridden to throw unchecked exceptions; these also participate in primary/suppressed exception behavior.
* Do not confuse try-with-resources with `finally`-based manual closing:
  ```java
  // Manual closing is error-prone:
  Resource r = new Resource();
  try {
      // use r
  } finally {
      r.close();
  }
  ```
  Manual closing can leak resources if `close()` itself throws or if multiple resources need careful ordering; try-with-resources handles ordering and suppression automatically.
* A resource can be closed only once by the try-with-resources mechanism for that header; do not also call `close()` explicitly unless your resource is designed for duplicate closes.
* If a class implements `AutoCloseable` with `close() throws Exception`, use of `try (Resource r = ...)` requires the surrounding method to handle/declare `Exception`; using a subtype whose `close()` is narrower can avoid that requirement.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `class R implements AutoCloseable { public void close() {} }` used in `try (R r = new R()) { }` | **Valid (compiles)** | `close()` narrows to no checked exception. |
| `try (String s = "x") { }` | **Compiler Error** | `String` does not implement `AutoCloseable`. |
| `try (R r = new R()) { r = null; }` | **Compiler Error** | Resource variable is implicitly final and cannot be assigned. |
| `R r = new R(); try (r) { }` (not reassigned) | **Valid (compiles)** | Java 9+ effectively final variable resource syntax. |
| `R r = new R(); r = new R(); try (r) { }` | **Compiler Error** | Variable is not effectively final. |
| `try (R r = new R()) { } catch (Exception e) { System.out.println(r); }` | **Compiler Error** | Resource variable `r` is out of scope in `catch`. |
| `try (R r = new R()) { System.out.println("body"); }` where `close()` throws `Exception` | **Compiler Error** outside a method that catches/declares | Unreported checked `Exception` from implicit `close()`. |
| Normal body with resources opened `a`, `b` | **Valid output:** `open a`, `open b`, `body`, `close b`, `close a` | Open left-to-right; close right-to-left. |
| Body throws `IllegalStateException("body")`; close of `b` throws `Exception("close-b")` | **Valid output:** caught `body`; suppressed contains `close-b` | Body exception primary; close exception suppressed. |
| Normal body; close of `b` throws `Exception("close-b")` | **Runtime Exception:** `close-b` | No body exception, so close exception is primary. |
| Normal body; close of `b` throws `close-b`, then close of `a` throws `close-a` | **Runtime Exception:** primary `close-b`; suppressed `close-a` | First close failure primary; subsequent close failure suppressed. |
| Body throws `body`; both closes throw | **Runtime Exception:** primary `body`; suppressed contains close exceptions | Body exception remains primary; close failures suppressed. |
| Resource constructor of `b` throws after `a` opened | **Runtime Exception:** initializer failure; `a` is closed | Previously initialized resources are closed. |
| `try (R r = null) { System.out.println("ok"); }` | **Valid output:** `ok` | Null resource has no `close()` invoked. |
| Try body returns a value; `close()` throws | **Runtime Exception:** close exception | Close failure replaces/discards the return. |
| `try (R r = new R()) { throw new RuntimeException("body"); } catch (RuntimeException e) { ... } finally { ... }` | **Valid output:** close runs before catch/finally | Resources close before catch/finally. |
| `try (var r = new R()) { }` | **Valid (compiles)** if `R implements AutoCloseable` | `var` infers resource type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Resource Ordering and Automatic Closing
```java
class NamedResource implements AutoCloseable {
    private final String name;

    NamedResource(String name) {
        this.name = name;
        System.out.println("open " + name);
    }

    @Override
    public void close() {
        System.out.println("close " + name);
    }
}

public class ResourceOrderDemo {
    public static void main(String[] args) {
        try (NamedResource first = new NamedResource("first");
             NamedResource second = new NamedResource("second")) {
            System.out.println("using resources");
        }
        // Output:
        // open first
        // open second
        // using resources
        // close second
        // close first
    }
}
```

### B. Suppressed Exceptions
```java
class FailingResource implements AutoCloseable {
    private final String name;
    private final boolean failOnClose;

    FailingResource(String name, boolean failOnClose) {
        this.name = name;
        this.failOnClose = failOnClose;
        System.out.println("open " + name);
    }

    @Override
    public void close() throws Exception {
        System.out.println("close " + name);
        if (failOnClose) {
            throw new Exception("close-" + name);
        }
    }
}

public class SuppressedExceptionDemo {
    public static void main(String[] args) throws Exception {
        try (FailingResource a = new FailingResource("a", false);
             FailingResource b = new FailingResource("b", true)) {
            throw new IllegalStateException("body");
        } catch (IllegalStateException e) {
            System.out.println("primary: " + e.getMessage());
            for (Throwable suppressed : e.getSuppressed()) {
                System.out.println("suppressed: " + suppressed.getMessage());
            }
        }
        // Output:
        // open a
        // open b
        // close b
        // close a
        // primary: body
        // suppressed: close-b
    }
}
```

### C. Close Exceptions Without a Body Exception
```java
public class CloseFailureDemo {
    public static void main(String[] args) {
        try {
            try (FailingResource a = new FailingResource("a", true);
                 FailingResource b = new FailingResource("b", true)) {
                System.out.println("normal body");
            }
        } catch (Exception e) {
            System.out.println("primary: " + e.getMessage());
            for (Throwable suppressed : e.getSuppressed()) {
                System.out.println("suppressed: " + suppressed.getMessage());
            }
        }
        // Output:
        // open a
        // open b
        // normal body
        // close b
        // close a
        // primary: close-b
        // suppressed: close-a
    }
}
```

### D. Java 9 Effectively Final Resource Variable
```java
class QuietResource implements AutoCloseable {
    @Override
    public void close() {
        System.out.println("closed");
    }
}

public class EffectiveFinalResourceDemo {
    public static void main(String[] args) {
        QuietResource resource = new QuietResource();
        try (resource) {
            System.out.println("in try");
        }
        // Output:
        // in try
        // closed

        // DOES NOT COMPILE: resource reassigned before try
        // QuietResource other = new QuietResource();
        // other = new QuietResource();
        // try (other) { }
    }
}
```

### E. Scope, Catch/Finally Order, and Checked `close()`
```java
class CheckedCloseResource implements AutoCloseable {
    @Override
    public void close() throws Exception {
        System.out.println("close");
        throw new Exception("close failed");
    }
}

public class ResourceScopeDemo {
    public static void main(String[] args) {
        try (CheckedCloseResource r = new CheckedCloseResource()) {
            System.out.println("body");
        } catch (Exception e) {
            System.out.println("catch: " + e.getMessage());
        } finally {
            System.out.println("finally");
        }
        // Output:
        // body
        // close
        // catch: close failed
        // finally

        // DOES NOT COMPILE: resource variable is not in scope in catch/finally
        // try (QuietResource q = new QuietResource()) {
        //     System.out.println("body");
        // } finally {
        //     System.out.println(q);
        // }
    }
}
```
