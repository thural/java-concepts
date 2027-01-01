# Creating a Modular Program (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: module source layout, `module-info.java`, `javac` module compilation, modular JAR packaging, running modules, and classpath versus module-path loading.

---

## 1. Core Concepts & Exam Rules

### A. Source Layout
* Module source trees use a **module directory** named after the module at the root of `--module-source-path`:
  ```text
  src/
    com.example.app/
      module-info.java
      com/example/app/Main.java
      com/example/app/Service.java
  ```
* The `module-info.java` file is at the **root** of its module directory, beside (not inside) the package directories.
* The package directory structure must match the package declaration (`com.example.app` -> `com/example/app`).
* A module source tree can contain multiple module directories; each module directory has its own `module-info.java` and packages.
* A module's packages cannot be split across two named modules (split packages are invalid when both modules are resolved).

### B. Writing the Module Descriptor
* A minimal executable module still only needs an optional `exports` if other modules must access it:
  ```java
  module com.example.app {
      exports com.example.app;
  }
  ```
* The module declaration's name must match the module directory name when using `--module-source-path` compilation.
* Main class does not have to be exported to be launched by the module launcher, but any package used by other modules must be exported.
* `module-info.java` is compiled into `module-info.class` at the root of the module's output directory.

### C. Compiling Modules
* Compile a single module in a module source tree:
  ```text
  javac -d out --module-source-path src --module com.example.app
  ```
* Compile multiple modules in one invocation (comma-separated module names):
  ```text
  javac -d out --module-source-path src --module com.example.app,com.example.lib
  ```
* `--module` (`-m`) requires `-d`; otherwise `javac` reports:
  `error: class output directory must be specified if -m option is used`.
* `--module-source-path` expects the module directory layout `root/<module-name>/...`. A plain source tree without module directories can be compiled with ordinary `javac -d out src/module-info.java src/com/example/app/*.java` when no multi-module source-path lookup is needed.
* Compiling a module that `requires` another module requires the dependency to be available on `--module-path` or in the same `--module-source-path` compilation:
  ```text
  javac --module-path libs -d out src/com.example.app/module-info.java src/com.example.app/com/example/app/*.java
  ```
* Output layout after compiling with `--module-source-path`:
  ```text
  out/
    com.example.app/
      module-info.class
      com/example/app/Main.class
  ```

### D. Packaging a Modular JAR
* Create a modular JAR from the module's exploded output directory:
  ```text
  jar --create --file mods/com.example.app.jar \
      --main-class com.example.app.Main \
      -C out/com.example.app .
  ```
* `--main-class` writes the `Main-Class` attribute into the JAR manifest. `jar` may also use `--main-class` without a manifest file.
* Key contents of a modular JAR:
  * `module-info.class` at the JAR root.
  * Classes in their normal package directories.
  * Optional `META-INF/MANIFEST.MF` with `Main-Class`.
* Inspect a modular JAR:
  ```text
  jar --describe-module --file mods/com.example.app.jar
  ```
* `jar --describe-module` reports the module name, `exports`, `requires`, `main-class`, and (for automatic modules) that it is automatic.
* A modular JAR can also be created with `jar --create --file ... -C out/module .` and later run with an explicit main class instead of `--main-class`.

### E. Running a Modular Program
* Run a module using its main-class manifest attribute:
  ```text
  java --module-path mods --module com.example.app
  ```
* Run a module with an explicit main class:
  ```text
  java --module-path mods --module com.example.app/com.example.app.Main
  ```
* Short option equivalents:
  * `-p` for `--module-path`
  * `-m` for `--module`
* `--module-path` entries can be modular JARs or exploded module directories. For a multi-module build output such as `out/` or `mods/`, pass the parent path containing the module JARs/subdirectories; for a single exploded module, the directory containing `module-info.class` can be supplied directly.
* Running a modular JAR on the classpath:
  ```text
  java -cp mods/com.example.app.jar com.example.app.Main
  ```
  works, but loads the class in the **unnamed module**; the module descriptor is ignored for classpath class loading.
* Running a modular JAR with `java -jar mods/com.example.app.jar` uses its `Main-Class` manifest entry, but treats it as a classpath-style launch; the module descriptor is not used to establish module readability.

### F. Common Compilation and Launcher Traps
* `javac -d out --module-source-path src --module com.example.app` compiles **only** that module; modules it requires must already be compiled on the module path or source path.
* If the module directory name does not match the declared module name, `--module-source-path` compilation fails to find the module or reports the mismatch.
* If `module-info.java` is inside a package directory instead of the module directory root, it is treated as an invalid/ordinary source file and module compilation fails.
* Forgetting `-d` with `--module` is a compile error.
* Forgetting `--module-path` when the module requires another module gives `error: module not found: ...` at compile time and `FindException: Module ... not found, required by ...` at runtime.
* Running a module with `-m module` when the JAR has no `Main-Class` fails; use `-m module/main.Class`.
* A main class can exist in a package that is not exported, but other modules cannot use that package.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `javac -d out --module-source-path src --module com.example.app` | **Valid** | Compiles `module-info.java` and module classes. |
| `javac --module-source-path src -m com.example.app` (no `-d`) | **Compiler Error** | `class output directory must be specified if -m option is used` (with `--module`, `-d` is mandatory). |
| `javac -d out --module-source-path src --module wrong.name` when directory is `com.example.app` | **Compiler Error** | Module not found in module source path or name mismatch. |
| `javac` compile of module requiring `com.example.lib` with `--module-path libs` where `libs/com.example.lib.jar` exists | **Valid** | Dependency resolved from module path. |
| `javac` compile of module requiring missing `com.example.lib` | **Compiler Error** | `module not found: com.example.lib`. |
| `java --module-path mods -m com.example.app` with `Main-Class` in JAR | **Valid output:** main runs | Launcher derives main class from manifest. |
| `java --module-path mods -m com.example.app/com.example.app.Main` | **Valid output:** main runs | Explicit main class supplied. |
| `java --module-path mods -m com.example.app` when no `Main-Class` is present | **Launcher Error** | Main class not found/specified; use `-m module/mainClass`. |
| `java -cp mods/com.example.app.jar com.example.app.Main` | **Valid output:** main runs in **unnamed module** | Modular descriptor ignored in classpath mode. |
| `jar --describe-module --file mods/com.example.app.jar` | **Valid output:** module descriptor summary | Shows exports, requires, and `main-class` if present. |
| `jar --describe-module --file plain.jar` (no descriptor) | **Valid output:** `automatic` module derived from filename | `No module descriptor found. Derived automatic module.` |

---

## 2. Code Snippets & Edge-Case Examples

### A. Complete Single-Module Program
```java
/*
src/com.example.app/module-info.java:
module com.example.app {
    exports com.example.app;
}
*/
package com.example.app;

public class Main {
    public static void main(String[] args) {
        System.out.println("modular hello"); // modular hello
    }
}
// Commands:
// javac -d out --module-source-path src --module com.example.app
// jar --create --file mods/com.example.app.jar \
//     --main-class com.example.app.Main -C out/com.example.app .
// java --module-path mods --module com.example.app
// Output:
// modular hello
```

### B. Module with a Non-Exported Helper Package
```java
/*
src/com.example.greeter/module-info.java:
module com.example.greeter {
    exports com.example.greeter.api;
}
*/
package com.example.greeter.api;

import com.example.greeter.internal.Helper;

public class Greeter {
    public static String message() {
        return Helper.prefix() + "Java"; // Hello Java
    }
}
```
```java
package com.example.greeter.internal;

public class Helper {
    static String prefix() {
        return "Hello ";
    }
}
// Another module may use com.example.greeter.api.Greeter, but it cannot
// access com.example.greeter.internal.Helper because internal is not exported:
// import com.example.greeter.internal.Helper; // DOES NOT COMPILE
```

### C. Missing Dependency Trap
```java
/*
module com.example.app {
    requires com.example.lib;
}
*/
// Compiling only app without com.example.lib available:
// javac -d out src/com.example.app/module-info.java ...
// DOES NOT COMPILE: module not found: com.example.lib
```

### D. Module Name / Directory Mismatch
```text
src/
  app/
    module-info.java       // declares: module com.example.app { }
    com/example/app/Main.java
```
```text
javac -d out --module-source-path src --module com.example.app
// DOES NOT COMPILE (module source path expects src/com.example.app/):
// module com.example.app not found in module source path
```

### E. Classpath Uses Unnamed Module
```java
public class Main {
    public static void main(String[] args) {
        Module module = Main.class.getModule();
        System.out.println(module.isNamed()); // false
        System.out.println(module.getName()); // null
    }
}
// Compiled and run on the classpath:
// javac -d out Main.java
// java -cp out Main
// Output:
// false
// null
```
