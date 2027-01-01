# Recognizing Exception Classes (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: Common checked exceptions, runtime exceptions, errors, their hierarchy relationships, and the triggers tested on the exam.

---

## 1. Core Concepts & Exam Rules

### A. Runtime Exception Classes (`RuntimeException` subclasses)
| Exception class | Typical trigger | Important superclass/relationship |
| :--- | :--- | :--- |
| `ArithmeticException` | Integer division by zero, e.g. `1 / 0` | `RuntimeException` |
| `ArrayIndexOutOfBoundsException` | Invalid array index | `IndexOutOfBoundsException` |
| `IndexOutOfBoundsException` | Invalid index on a `List` or other indexed structure | `RuntimeException` |
| `StringIndexOutOfBoundsException` | Invalid `charAt`/`substring` index | `IndexOutOfBoundsException` |
| `ClassCastException` | Invalid reference cast or polluted generic collection access | `RuntimeException` |
| `NullPointerException` | Dereferencing/invoking a member on `null` | `RuntimeException` |
| `IllegalArgumentException` | Invalid method argument | `RuntimeException` |
| `NumberFormatException` | Failed numeric parsing, e.g. `Integer.parseInt("x")` | `IllegalArgumentException` |
| `IllegalStateException` | Object is not in a valid state for the operation | `RuntimeException` |
| `UnsupportedOperationException` | Operation not supported, e.g. mutating an immutable collection | `RuntimeException` |
| `NegativeArraySizeException` | Array created with negative length | `RuntimeException` |
| `ArrayStoreException` | Storing incompatible reference type into an array | `RuntimeException` |
| `NoSuchElementException` | Requesting an element that does not exist, e.g. `Optional.get()`/empty iterator `next()` | `RuntimeException` |
| `DateTimeException` | Invalid date/time value or unsupported temporal operation | `RuntimeException` |
| `DateTimeParseException` | Failed parsing of a date/time string | `DateTimeException` |
| `MissingResourceException` | Missing resource bundle or key | `RuntimeException` |
| `SecurityException` | Security manager/access violation | `RuntimeException` |

* `NumberFormatException` is the most common exam double-catch trap: catching `NumberFormatException` or `IllegalArgumentException` both catch it.
* `ArrayIndexOutOfBoundsException`, `StringIndexOutOfBoundsException`, and `IndexOutOfBoundsException` are related: `catch (IndexOutOfBoundsException e)` catches both array and string index failures.
* **Floating-point division does not throw `ArithmeticException`:** `1.0 / 0` produces `Infinity`; `0.0 / 0.0` produces `NaN`. Only integer division/modulo by zero throws `ArithmeticException`.
* `ClassCastException` can occur even with a cast that compiles, such as casting an `Object` reference or reading the wrong type from a raw/generic collection.

### B. Checked Exception Classes (`Exception` subclasses not extending `RuntimeException`)
| Checked exception | Typical trigger / API |
| :--- | :--- |
| `IOException` | General I/O failure; parent of many I/O exceptions |
| `FileNotFoundException` | Attempting to open a missing or inaccessible file; extends `IOException` |
| `EOFException` | EOF reached while reading a stream; extends `IOException` |
| `MalformedURLException` | Invalid URL string; extends `IOException` |
| `UnknownHostException` | Hostname cannot be resolved; extends `IOException` |
| `SQLException` | Database access error |
| `ParseException` | Failed parsing in `java.text` formatting/parsing APIs |
| `InterruptedException` | Blocking thread operation interrupted (`sleep`, `wait`, `join`) |
| `ClassNotFoundException` | `Class.forName` cannot locate a class; extends `ReflectiveOperationException` |
| `NoSuchFieldException` / `NoSuchMethodException` | Reflection lookup failure; extend `ReflectiveOperationException` |
| `CloneNotSupportedException` | `clone()` called without `Cloneable` support |

* Checked exceptions require catching or declaring. Example: `new FileReader("missing.txt")` declares `FileNotFoundException`; the caller must handle or declare it.
* Catching a **superclass** such as `IOException` handles `FileNotFoundException`, `EOFException`, and other I/O subclasses.
* **`ClassNotFoundException` is checked; `NoClassDefFoundError` is an `Error`.** They are distinct and are not interchangeable in catch blocks.
* `ParseException` (in `java.text`) is checked, while `DateTimeParseException` (in `java.time.format`) is an unchecked `RuntimeException`.

### C. Error Classes (`Error` subclasses)
| Error | Typical trigger |
| :--- | :--- |
| `AssertionError` | An `assert` statement fails; assertions are enabled only with `-ea`/`-enableassertions` |
| `ExceptionInInitializerError` | Static initialization fails due to an exception; original failure is available as the cause |
| `StackOverflowError` | Excessive/deep recursion exhausts the stack |
| `NoClassDefFoundError` | A class needed at runtime cannot be found/initialized |
| `OutOfMemoryError` | JVM cannot allocate more memory |
| `VirtualMachineError` | Superclass of many fatal JVM errors such as `StackOverflowError` and `OutOfMemoryError` |

* `Error` is unchecked. `catch (Exception e)` will **not** catch an `Error`; use `catch (Error e)` or `catch (Throwable e)` (generally discouraged for recoverable application logic).
* `ExceptionInInitializerError` wraps the exception thrown while running a class’s static initializer. For example, `static int x = 1 / 0;` causes `ExceptionInInitializerError` with `ArithmeticException` as its cause when the class is initialized.
* `AssertionError` is thrown only when assertions are enabled. With assertions disabled, an `assert` statement performs no check and does not fail.
* `NoClassDefFoundError` happens at runtime when the class was available at compile time but missing/incompatible during execution; `ClassNotFoundException` is a checked exception thrown by explicit loading APIs such as `Class.forName`.

### D. Exception Hierarchy and Catch Compatibility
* `Throwable` is the root of both `Error` and `Exception`. `Exception` itself is checked; `RuntimeException` is unchecked.
* Catching a subclass before a superclass is required:
  * `catch (NumberFormatException e)` before `catch (IllegalArgumentException e)`.
  * `catch (FileNotFoundException e)` before `catch (IOException e)`.
  * `catch (ArrayIndexOutOfBoundsException e)` before `catch (IndexOutOfBoundsException e)`.
* Multi-catch alternatives must not be related by subclassing:
  * Valid: `catch (NumberFormatException | DateTimeParseException e)` (siblings, both unchecked).
  * Invalid: `catch (NumberFormatException | IllegalArgumentException e)`.
  * Invalid: `catch (FileNotFoundException | IOException e)`.
* `catch (Exception e)` catches both checked exceptions (other than `Error`) and runtime exceptions, but not errors.
* `catch (Throwable e)` catches everything, including errors; it is legal Java but rarely appropriate in application code.
* Checked exceptions that are never thrown by a `try` body cannot be caught specifically; for example, wrapping `Integer.parseInt("x")` in `catch (IOException e)` does not compile.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `int x = 1 / 0;` | **Runtime Exception** | `ArithmeticException: / by zero`. |
| `System.out.println(1.0 / 0);` | **Valid output:** `Infinity` | Floating-point division does not throw `ArithmeticException`. |
| `int[] a = new int[1]; a[1] = 5;` | **Runtime Exception** | `ArrayIndexOutOfBoundsException`. |
| `List.of(1, 2).get(2);` | **Runtime Exception** | `IndexOutOfBoundsException`. |
| `"abc".charAt(5);` | **Runtime Exception** | `StringIndexOutOfBoundsException`; also caught by `IndexOutOfBoundsException`. |
| `Integer.parseInt("abc");` | **Runtime Exception** | `NumberFormatException`; also caught by `IllegalArgumentException`. |
| `Integer.valueOf("12.5");` | **Runtime Exception** | `NumberFormatException`. |
| `Object o = "text"; Integer i = (Integer) o;` | **Runtime Exception** | `ClassCastException`. |
| `int[] a = new int[-1];` | **Runtime Exception** | `NegativeArraySizeException`. |
| `Object[] a = new String[1]; a[0] = Integer.valueOf(1);` | **Runtime Exception** | `ArrayStoreException`. |
| `String s = null; s.length();` | **Runtime Exception** | `NullPointerException`. |
| `List.of(1).add(2);` | **Runtime Exception** | `UnsupportedOperationException`; immutable list. |
| `Optional.empty().get();` | **Runtime Exception** | `NoSuchElementException`. |
| `new ArrayList<>().iterator().next();` | **Runtime Exception** | `NoSuchElementException`. |
| `LocalDate.parse("not-a-date");` | **Runtime Exception** | `DateTimeParseException` (subclass of `DateTimeException`). |
| `LocalDate.of(2025, 13, 1);` | **Runtime Exception** | `DateTimeException: Invalid value for MonthOfYear`. |
| `ResourceBundle.getBundle("MissingBundle");` | **Runtime Exception** | `MissingResourceException`. |
| `new FileReader("missing.txt");` without handling/declaring | **Compiler Error** | Checked `FileNotFoundException` must be caught or declared. |
| `try { new FileReader("missing.txt"); } catch (IOException e) { }` | **Valid (compiles)** | `IOException` handles `FileNotFoundException`; runtime behavior depends on file presence. |
| `Class.forName("no.such.Class");` without handling/declaring | **Compiler Error** | Checked `ClassNotFoundException` must be caught or declared. |
| `try { Class.forName("no.such.Class"); } catch (ClassNotFoundException e) { }` | **Valid (compiles)** | Runtime failure caught as `ClassNotFoundException`. |
| `try { ... } catch (NumberFormatException \| IllegalArgumentException e)` | **Compiler Error** | Alternatives are related by subclassing. |
| `catch (Exception e)` around code throwing `AssertionError` | **Valid (compiles); does not catch** | `Exception` does not catch `Error`. |
| `assert false : "boom";` run with `java -ea` | **Runtime Exception** | `AssertionError: boom`. |
| `assert false : "boom";` run without `-ea` | **Valid; no exception** | Assertions disabled. |
| Accessing a class whose `static int x = 1 / 0;` initialization fails | **Runtime Exception** | `ExceptionInInitializerError`; cause is `ArithmeticException`. |
| Infinite recursion | **Runtime Exception/Error** | `StackOverflowError` (an `Error`, not an `Exception`). |

---

## 2. Code Snippets & Edge-Case Examples

### A. Common Runtime Exceptions
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public class RuntimeExceptionDemo {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("ArithmeticException"); // ArithmeticException
        }

        System.out.println(1.0 / 0); // Infinity
        System.out.println(0.0 / 0.0); // NaN

        try {
            Object value = "text";
            Integer number = (Integer) value;
        } catch (ClassCastException e) {
            System.out.println("ClassCastException"); // ClassCastException
        }

        try {
            List.of(1, 2).add(3);
        } catch (UnsupportedOperationException e) {
            System.out.println("UnsupportedOperationException"); // UnsupportedOperationException
        }

        try {
            Optional.empty().get();
        } catch (java.util.NoSuchElementException e) {
            System.out.println("NoSuchElementException"); // NoSuchElementException
        }

        try {
            new ArrayList<String>().iterator().next();
        } catch (java.util.NoSuchElementException e) {
            System.out.println("NoSuchElementException"); // NoSuchElementException
        }
    }
}
```

### B. Hierarchy Relationships in Catch Blocks
```java
import java.util.List;

public class ExceptionHierarchyDemo {
    public static void main(String[] args) {
        try {
            Integer.parseInt("abc");
        } catch (NumberFormatException e) {
            System.out.println("more specific"); // more specific
        } catch (IllegalArgumentException e) {
            System.out.println("unreachable alternative");
        }

        try {
            Integer.parseInt("abc");
        } catch (IllegalArgumentException e) {
            System.out.println("superclass catch works"); // superclass catch works
        }

        try {
            List.of(1, 2).get(5);
        } catch (IndexOutOfBoundsException e) {
            System.out.println("list index failure"); // list index failure
        }

        try {
            int[] values = new int[1];
            System.out.println(values[2]);
        } catch (IndexOutOfBoundsException e) {
            System.out.println("array index caught by superclass"); // array index caught by superclass
        }
    }
}
```

### C. Checked Exceptions
```java
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;

public class CheckedExceptionDemo {
    static void openMissing() {
        try {
            FileReader reader = new FileReader("/definitely/not/here/ocp-demo.txt");
            reader.close();
        } catch (FileNotFoundException e) {
            System.out.println("FileNotFoundException"); // FileNotFoundException
        } catch (IOException e) {
            System.out.println("other IOException");
        }
    }

    public static void main(String[] args) {
        openMissing();

        try {
            Class.forName("no.such.Class");
        } catch (ClassNotFoundException e) {
            System.out.println("ClassNotFoundException"); // ClassNotFoundException
        }
    }
}
```

### D. Errors and Error Causes
```java
public class ErrorDemo {
    static class BrokenInitializer {
        static int value = 1 / 0;
    }

    public static void main(String[] args) {
        try {
            System.out.println(BrokenInitializer.value);
        } catch (ExceptionInInitializerError e) {
            System.out.println("initializer error"); // initializer error
            System.out.println(e.getCause().getClass().getSimpleName()); // ArithmeticException
        }

        // Run with -ea to trigger AssertionError:
        try {
            assert false : "boom";
        } catch (AssertionError e) {
            System.out.println(e.getMessage()); // boom (with -ea only)
        }

        try {
            throw new NoClassDefFoundError("MissingClass");
        } catch (Error e) {
            System.out.println(e.getClass().getSimpleName() + ": " + e.getMessage());
            // NoClassDefFoundError: MissingClass
        }
    }
}
```

### E. Catch-Order and Multi-Catch Traps
```java
import java.time.format.DateTimeParseException;

public class ExceptionTrapDemo {
    static void multiCatch() {
        try {
            Integer.parseInt("abc");
        } catch (NumberFormatException | DateTimeParseException e) {
            System.out.println(e.getClass().getSimpleName());
            // NumberFormatException
        }
    }

    public static void main(String[] args) {
        multiCatch();

        // DOES NOT COMPILE: alternatives are related by subclassing
        // try { Integer.parseInt("abc"); }
        // catch (NumberFormatException | IllegalArgumentException e) { }

        // DOES NOT COMPILE: IOException is never thrown in the try body
        // try { Integer.parseInt("abc"); } catch (IOException e) { }

        // Runtime error is not caught by Exception:
        try {
            throw new AssertionError("fatal");
        } catch (Exception e) {
            System.out.println("wrong catch");
        } catch (Error e) {
            System.out.println("caught Error"); // caught Error
        }
    }
}
```
