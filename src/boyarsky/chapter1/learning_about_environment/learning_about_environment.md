# Learning About the Environment (OCP Java SE 21 | 1Z0-830)

**Chapter 1: Building Blocks** | Scope: JDK, JRE, and JVM roles, compilation and execution flow, class files, and command-line environment basics.

---

## 1. Core Concepts & Exam Rules

### A. JDK vs. JRE vs. JVM
| Component | Purpose | Key Exam Rule |
| :--- | :--- | :--- |
| **JVM (Java Virtual Machine)** | Executes compiled bytecode (`.class` files) | Platform-specific; makes Java bytecode portable |
| **JRE (Java Runtime Environment)** | JVM + core libraries needed to run Java applications | Enough to run programs, not compile them |
| **JDK (Java Development Kit)** | JRE + development tools such as `javac`, `java`, `jar`, `javadoc` | Required to compile Java source code |

* **Source to execution flow:**
  1. Write `.java` source files.
  2. Compile with `javac FileName.java` to produce `FileName.class` bytecode.
  3. Run with `java ClassName` (the JVM initializes the class and invokes `main()`).
* **Bytecode portability:** The same `.class` file can run on any platform with a compatible JVM.

---

### B. Compiling and Running from the Command Line
* **Compile a single file:** `javac Hello.java` → creates `Hello.class` in the current directory.
* **Compile multiple files:** `javac Hello.java Helper.java` or `javac *.java`.
* **Run a class:** `java Hello` — use the **class name**, not the filename (`java Hello.java` runs source-file mode in modern Java; `java Hello.class` is invalid).
* **Package-aware execution:**
  * Source: `package com.example;` in `com/example/Hello.java`.
  * Compile: `javac com/example/Hello.java`.
  * Run from the classpath root: `java com.example.Hello` (fully qualified class name).
* **Classpath (`-cp` / `-classpath`):** Tells the JVM/tools where to find user classes and libraries (e.g., `java -cp out com.example.Hello`).
* **Directory/file naming:** A `public` top-level class must live in a file with the exact same name (`public class Hello` → `Hello.java`).
* **Multiple classes in one file:** Allowed only if at most one top-level class is `public`; the filename must match the `public` class (or any class name if none are `public`).
* **Compiled artifacts:** `.class` files are bytecode, not native machine code. `javac` does **not** run the program, and `java` does **not** recompile source (unless using single-file source mode).

---

### C. Common Environment Errors & Behaviors

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Running `java Hello` after editing `Hello.java` without recompiling | **Runs old `.class` behavior** | `java` executes existing bytecode; it does not invoke `javac`. |
| Running `java Hello.class` | **Error** | Pass the class name (`java Hello`), not the `.class` filename. |
| Running `java com.example.Hello` from outside the classpath root | **`NoClassDefFoundError` / class not found** | The JVM searches classpath directories/packages; `com/example/Hello.class` must be reachable from the classpath root. |
| Two `public` top-level classes in one `.java` file | **Compiler Error** | At most one top-level class may be `public`. |
| `public class Hello` stored in `Main.java` | **Compiler Error** | Public class name must match the filename. |
| Compiling source that references an unavailable library class | **Compiler Error** (`cannot find symbol`) | Required class must be on the compile classpath. |
| Running a class whose `main()` signature is invalid | **Runtime Error** | JVM cannot find a valid entry point (`public static void main(String[] args)`). |
| Executing `javac` with no JRE/JDK installed | **Command not found / tool unavailable** | `javac` is supplied by the JDK, not a bare runtime. |
| `java Hello` with arguments `a b` | **Valid** | Arguments appear in `main(String[] args)` as `args[0]`, `args[1]` (zero-indexed). |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Compile and Run
```java
// File: Hello.java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, OCP!");
        System.out.println("Args count: " + args.length);
    }
}
```

```text
javac Hello.java
java Hello one two
# Output:
# Hello, OCP!
# Args count: 2
```

### B. Package Alignment and Classpath Execution
```java
// File: src/com/example/App.java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Running from package com.example");
    }
}
```

```text
javac -d out src/com/example/App.java
java -cp out com.example.App
# Output:
# Running from package com.example
```

### C. Edge Case: Multiple Classes in One File
```java
// File: Main.java
class Helper {
    void help() {
        System.out.println("helper");
    }
}

public class Main {
    public static void main(String[] args) {
        new Helper().help();
        System.out.println("main");
    }
}
// Valid: only Main is public, and the filename matches Main.
// Output:
// helper
// main
```

### D. Common Traps
```java
// File: Main.java
/* DOES NOT COMPILE: public class Hello must be in Hello.java
public class Hello { }
*/

// Runtime/class-name traps:
// java Main.class  -> invalid; use java Main
// java Main       -> runs Main.class without recompiling Main.java
```
