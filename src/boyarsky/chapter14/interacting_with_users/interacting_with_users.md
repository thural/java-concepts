# Interacting with Users (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: `System.in`/`out`/`err`, `PrintStream`/`PrintWriter`, formatted console output, `BufferedReader`/`Scanner` input, closing standard streams, and `java.io.Console`.

---

## 1. Core Concepts & Exam Rules

### A. Printing Data to the User
* Standard streams on `java.lang.System`:
  * `System.in` is an `InputStream` for standard input.
  * `System.out` is a `PrintStream` for standard output.
  * `System.err` is a `PrintStream` for standard error.
* `System.out` and `System.err` are `PrintStream` objects; `PrintStream` extends `FilterOutputStream` and provides:
  * `print(...)` (no trailing newline).
  * `println(...)` (appends platform line separator).
  * `printf(String format, Object... args)` / `format(...)`.
  * `write(...)`, `flush()`, `close()`, `checkError()`.
* `System.out` and `System.err` are separate streams; their interleaving is not guaranteed. Use `System.err` for diagnostics/errors, `System.out` for normal output.
* `PrintStream` and `PrintWriter` convenience print methods do **not** declare checked `IOException`; they capture write errors internally and set an error flag.
  * `checkError()` flushes and returns `true` if an error has occurred.
  * `PrintStream`/`PrintWriter` can be used without try/catch for `IOException` on `println`/`printf`.
  * Constructors that open files can throw checked exceptions (for example `FileNotFoundException`/`IOException`).
* `PrintWriter` is the character-oriented analog:
  * Constructors accept `Writer`, `OutputStream`, file name, or `File` (plus optional charset/autoFlush).
  * `new PrintWriter(System.out, true)` wraps the standard output stream with auto-flush enabled.
  * `PrintWriter` has `println`, `printf`, `format`, `print`, `write`, `flush`, `close`, `checkError`.
* Auto-flush behavior:
  * `new PrintWriter(out, true)` flushes on `println`, `printf`, and `format` (not every `write`).
  * `new PrintStream(out, true)` flushes on newline/`println`, `printf`/`format`, and string/byte-array writes (not every `write(int)`); `System.out` is auto-flushing.
  * Call `flush()` explicitly before waiting for user input if a prompt must appear immediately.
* Formatting:
  * `printf`/`format` use `java.util.Formatter` syntax: `%s` string, `%d` integer, `%f` floating-point, `%b` boolean, `%c` char, `%n` platform line separator, `%%` literal percent.
  * Width/precision/flags: `%08d`, `%,d`, `%.2f`, `%-10s`, `%05.2f`.
  * `%n` uses the platform line separator; `\n` is a literal newline character.
  * `printf` is not localized unless you pass a `Locale` or use `String.format(Locale, ...)`; decimal separators for `%f` depend on locale.
  * A mismatched specifier/argument throws unchecked `IllegalFormatException` (for example `IllegalFormatConversionException`).
  * Null argument for `%s` prints `"null"`.
* `PrintStream`/`PrintWriter` do not throw on print errors; check `checkError()` if error detection matters. Once closed, further print calls typically do nothing and set the error flag.
* `System.setOut(PrintStream)` and `System.setErr(PrintStream)` can redirect streams (useful in tests); `System.setIn(InputStream)` changes standard input. Use carefully and restore originals if needed.

### B. Reading Input as an I/O Stream
* `System.in` is a raw `InputStream`; `System.in.read()` returns an `int` byte (`0..255`) or `-1` at EOF.
* Reading text:
  ```java
  BufferedReader in = new BufferedReader(
      new InputStreamReader(System.in, StandardCharsets.UTF_8));
  String line = in.readLine(); // null at EOF
  ```
  * `InputStreamReader` decodes bytes to characters using the supplied charset.
  * `BufferedReader.readLine()` returns a line without its terminator or `null` at EOF; it throws checked `IOException`.
  * Reading a raw `System.in.read()` one byte at a time is byte-oriented; use it for binary data, not text.
* `BufferedReader` input loop:
  ```java
  String line;
  while ((line = in.readLine()) != null) {
      // process line
  }
  ```
* `Scanner` (in `java.util`) is a common convenience for console/file input:
  * `new Scanner(System.in)` reads bytes from standard input using the platform default charset and parses numbers using the default locale; tokenizing uses whitespace as the default delimiter. `Scanner` also has constructors accepting an explicit charset/delimiter.
  * Methods: `nextLine()`, `next()`, `nextInt()`, `nextDouble()`, `hasNextLine()`, `hasNextInt()`, `useDelimiter(...)`.
  * `nextInt()` on non-numeric input throws unchecked `InputMismatchException`; `next()`/`nextInt()` with no token throws unchecked `NoSuchElementException`.
  * Mixing `nextInt()` and `nextLine()` often leaves the newline for `nextLine()`; consume it with an extra `nextLine()` if needed.
  * Closing a `Scanner` wrapping `System.in` closes the underlying `System.in`; avoid closing it while standard input is still needed (or use try-with-resources only for file scanners).
* Do not close `System.in` while the program still needs to read input; standard streams are shared JVM-level resources.
* Check for EOF (`null` from `readLine()`, `-1` from `read()`/`read(byte[])`) and handle invalid user input with validation/catches rather than assuming well-formed input.
* Console input methods (`BufferedReader.readLine`, `Scanner.next*`) throw unchecked or checked exceptions depending on API; `BufferedReader.readline` throws checked `IOException`, Scanner throws unchecked `InputMismatchException`/`NoSuchElementException`/`IllegalStateException`.
* If input is redirected (file/pipe/IDE), `System.console()` may be unavailable, but `System.in`/`BufferedReader`/`Scanner` still work.
* Always flush prompts (`System.out.flush()`) before blocking on input so the user sees the prompt.

### C. Closing System Streams
* `System.in`, `System.out`, and `System.err` are **static shared streams** representing process standard streams. Do **not** close them in ordinary application code.
* Closing `System.out`:
  * `System.out` is a `PrintStream`, which does not throw checked `IOException` on print methods; after close, subsequent `println` calls fail silently and `System.out.checkError()` returns `true`.
  * Closing a wrapper like `PrintWriter pw = new PrintWriter(System.out)` and then closing `pw` closes the underlying `System.out` too.
* Closing `System.err` similarly disables standard error output.
* Closing `System.in` disables further standard input reads; subsequent reads fail (typically with checked `IOException: Stream closed`).
* Try-with-resources around `new BufferedReader(new InputStreamReader(System.in))` or `new Scanner(System.in)` will close `System.in` at the end of the block:
  ```java
  // Avoid if System.in is needed again later:
  try (BufferedReader in = new BufferedReader(new InputStreamReader(System.in))) {
      ...
  } // closes System.in
  ```
* `System.out`/`System.err` generally should be flushed, not closed; if using a wrapper, flush it or close only streams you own (files, sockets, in-memory streams).
* `System.setOut(...)`/`setErr(...)` can replace standard streams for testing; `System.out` is not final and can be restored/replaced.
* `PrintStream.close()` flushes; `PrintWriter.close()` flushes and closes underlying writer. `checkError()` flushes before checking error state.
* `System.in`/`out`/`err` are initialized by the JVM; `null` only if explicitly replaced with `System.setOut(null)` etc. (which causes `NullPointerException` on later use; avoid).

### D. Acquiring Input with `Console`
* `java.io.Console` is a specialized class for interactive console I/O:
  ```java
  Console console = System.console();
  ```
* `System.console()` returns a `Console` or **`null`** if the JVM is not attached to an interactive console (for example, standard input/output is redirected, many IDEs, CI/test harnesses, background services).
* Guard against `null` before calling `Console` methods; calling a method on `null` throws `NullPointerException`.
* `Console` key methods:
  | Method | Behavior |
  | :--- | :--- |
  | `readLine()` | Reads a line from console with echoing; returns `String` without line terminator, or `null` at EOF. |
  | `readLine(String fmt, Object... args)` | Prints a formatted prompt, then reads a line. |
  | `readPassword()` | Reads a password without echoing; returns `char[]`, or `null` at EOF. |
  | `readPassword(String fmt, Object... args)` | Prints a formatted prompt, then reads a password without echoing. |
  | `printf(String fmt, Object... args)` / `format(...)` | Writes formatted text and returns `this` (`Console`) for chaining. |
  | `flush()` | Flushes console output. |
  | `writer()` | Returns a `PrintWriter` connected to the console. |
  | `reader()` | Returns a `Reader` connected to the console. |
  | `charset()` | Returns the console `Charset` (newer JDK API). |
* `readPassword()` returns `char[]` rather than `String` to discourage keeping plaintext passwords in immutable strings; clear the array after use:
  ```java
  char[] password = console.readPassword("Password: ");
  // use password
  Arrays.fill(password, '\0');
  ```
* `Console` methods do not declare checked `IOException`; underlying I/O failures may surface as unchecked `java.io.IOError` (an `Error`). They still can return `null` at EOF.
* `Console.readLine()` echoes input; `readPassword()` suppresses echo (when the terminal supports it).
* `Console` provides easy prompts and password hiding, but is unavailable in non-interactive environments; use `BufferedReader`/`Scanner` over `System.in` with explicit EOF/IO handling for general/redirected input.
* Formatting in `Console.printf` follows the same formatter rules as `System.out.printf`; `%n` produces the platform line separator.
* Do not close the `PrintWriter`/`Reader` returned by `console.writer()`/`console.reader()` if you might need the console again; flush instead, because closing may close underlying console streams.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `System.console()` when stdin/stdout redirected or in many IDEs | **Valid output:** `null` | No interactive console attached. |
| Calling `System.console().readLine()` when no console | **Runtime Exception** | Unchecked `NullPointerException` on `null` receiver. |
| `Console console = System.console(); if (console != null) console.readLine();` | **Valid** | Safe null guard. |
| `console.readLine()` with interactive input `"Ada\n"` | **Valid output:** `"Ada"` | Line terminator stripped; input echoed. |
| `console.readPassword()` | **Valid output:** `char[]` | No echo; returns char array (not String). |
| Assigning `console.readPassword()` directly to `String` | **Compiler Error** | Incompatible types: `char[]` cannot convert to `String`. |
| `console.readLine()` at EOF | **Valid output:** `null` | EOF sentinel. |
| `System.in.read()` at EOF | **Valid output:** `-1` | EOF sentinel for byte input. |
| `BufferedReader.readLine()` at EOF | **Valid output:** `null` | EOF sentinel for line input. |
| `BufferedReader.readLine()` without catch/throws | **Compiler Error** | Checked `IOException`. |
| `System.out.printf("%d", 42)` | **Valid output:** `42` | Matching format specifier. |
| `System.out.printf("%d", "text")` | **Runtime Exception** | Unchecked `IllegalFormatConversionException`. |
| `System.out.printf("%s%n", "hi")` | **Valid output:** `hi` followed by platform newline | `%s` formats string; `%n` newline. |
| `System.out.printf(Locale.US, "%,.2f%n", 12345.678)` | **Valid output:** `12,345.68` | Locale controls decimal/grouping characters. |
| `System.out.println` with no arguments | **Valid output:** blank line | Prints only platform line separator. |
| `new PrintWriter(System.out).println("x")` then program exits | **Output may be missing** if writer not flushed/closed | PrintWriter buffers; autoFlush is `false` by default. |
| `new PrintWriter(System.out, true).println("x")` | **Valid output:** `x` flushed | AutoFlush true flushes on `println`. |
| `System.out.close(); System.out.println("later");` | **No exception; no output**; `checkError()` true | PrintStream swallows post-close write error. |
| `new PrintWriter(System.out).close(); System.out.println("later");` | **No output**; underlying `System.out` is closed | Closing wrapper closes underlying standard stream. |
| Try-with-resources wraps `System.in` and exits | **`System.in` is closed** | Later reads may throw `IOException` ("Stream closed"). |
| `new Scanner(System.in).nextInt()` on input `"abc"` | **Runtime Exception** | Unchecked `InputMismatchException`. |
| `new Scanner(System.in).nextInt()` with no token available | **Runtime Exception** | Unchecked `NoSuchElementException`. |
| `new Scanner(System.in).nextLine()` at EOF | **Runtime Exception** | Unchecked `NoSuchElementException` when no line is available (unlike `BufferedReader.readLine()` returning `null`). |
| `Scanner` over `"42\n"` then `nextInt()` followed immediately by `nextLine()` | **Second read returns `""`** | `nextInt()` leaves the newline; consume it with another `nextLine()`. |
| `System.out.println` and `System.err.println` interleaved | **Relative ordering unspecified** | Separate streams; do not depend on cross-stream order. |
| `System.setOut(null)` then `System.out.println(...)` | **Runtime Exception** | Unchecked `NullPointerException`. |
| `Console` method I/O failure | **Unchecked `IOError` possible** | Console methods do not declare checked `IOException`. |
| Closing `console.writer()` then using console output | **Console output may fail/be closed** | Wrapper close can close underlying console streams; flush instead. |
| A non-auto-flushing `PrintWriter`/`PrintStream` is used for a prompt and not flushed before blocking | **Output may remain buffered** | Call `flush()` before reading; `PrintWriter(out, true)` flushes on `println`/`printf`/`format`, and `System.out` is auto-flushing. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Formatted Output with `System.out.printf`
```java
import java.util.Locale;

public class PrintfDemo {
    public static void main(String[] args) {
        System.out.printf(Locale.US, "Name: %-8s Age: %03d%n", "Ada", 36);
        System.out.printf(Locale.US, "Price: %,.2f%n", 12345.678);
        System.out.printf(Locale.US, "Percent: %d%% Boolean: %b%n", 75, true);
    }
}
// Output:
// Name: Ada      Age: 036
// Price: 12,345.68
// Percent: 75% Boolean: true
```

### B. Reading a Line from `System.in` Without Closing It
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;

public class BasicInputDemo {
    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(
            new InputStreamReader(System.in, StandardCharsets.UTF_8));

        System.out.print("Name: ");
        System.out.flush();

        String name = in.readLine();
        if (name == null) {
            name = "(no input)";
        }
        System.out.println("Hello, " + name);

        // Do NOT close 'in' here: closing it closes System.in for the JVM.
    }
}
// Sample run (user types "Ada" and presses Enter):
// Name: Ada
// Hello, Ada
//
// With no input/EOF, it prints:
// Name: Hello, (no input)
```

### C. Interactive `Console` Example
```java
import java.io.Console;
import java.util.Arrays;

public class ConsoleInputDemo {
    public static void main(String[] args) {
        Console console = System.console();
        if (console == null) {
            System.out.println("No interactive console");
            return;
        }

        String name = console.readLine("Name: ");
        char[] password = console.readPassword("Password: ");
        console.printf("Hello, %s%n", name);
        console.printf("Password chars: %d%n",
            password == null ? 0 : password.length);

        if (password != null) {
            Arrays.fill(password, '\0');
        }
    }
}
// Sample interactive run:
// Name: Ada
// Password:
// Hello, Ada
// Password chars: 6
//
// In an environment without a console (redirected input/IDE), output is:
// No interactive console
```

### D. Closing `System.out` Suppresses Further Output
```java
public class CloseSystemOutDemo {
    public static void main(String[] args) {
        System.out.println("before"); // printed
        System.out.println(System.out.checkError()); // false
        System.out.close();
        System.out.println("after"); // silently ignored (no exception)
        System.err.println("error=" + System.out.checkError()); // error=true
    }
}
// Output (stdout):
// before
// false
// Output (stderr):
// error=true
// "after" is not printed because System.out was closed.
```

### E. Reading User Input with `Scanner`
```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ScannerInputDemo {
    public static void main(String[] args) {
        // Do not close: closing Scanner(System.in) closes System.in.
        Scanner scanner = new Scanner(System.in);

        System.out.print("Age: ");
        System.out.flush();
        try {
            int age = scanner.nextInt();
            scanner.nextLine(); // consume the rest of the line

            System.out.print("Name: ");
            System.out.flush();
            String name = scanner.nextLine();
            System.out.println(name + " is " + age);
        } catch (InputMismatchException e) {
            System.out.println("Invalid number");
        }
    }
}
// Sample run (user types "36", Return, "Ada", Return):
// Age: 36
// Name: Ada
// Ada is 36
//
// If the user types "abc" for age:
// Age: Invalid number
```

### F. `Scanner` Leftover Newline and Mismatch
```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ScannerBehaviorDemo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner("42\nAda\n");

        int number = scanner.nextInt();
        String leftover = scanner.nextLine();
        String name = scanner.nextLine();

        System.out.println(number); // 42
        System.out.println("[" + leftover + "]"); // []
        System.out.println(name); // Ada

        Scanner bad = new Scanner("abc");
        try {
            bad.nextInt();
        } catch (InputMismatchException e) {
            System.out.println("mismatch"); // mismatch
        }

        Scanner empty = new Scanner("");
        System.out.println(empty.hasNextLine()); // false
    }
}
// Output:
// 42
// []
// Ada
// mismatch
// false
```
