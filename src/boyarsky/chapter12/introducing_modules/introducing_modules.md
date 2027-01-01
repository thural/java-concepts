# Introducing Modules (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: module purpose, module descriptors, module path versus classpath, readability, encapsulation, and basic compile/run commands.

---

## 1. Core Concepts & Exam Rules

### A. What Is a Module?
* A **module** is a named, self-describing group of packages and resources with an explicit dependency and visibility boundary.
* Every module contains a **module descriptor** written in `module-info.java`; it compiles to `module-info.class` at the root of the module output/JAR.
* JPMS (Java Platform Module System, Java 9+) modularized the JDK itself. `java.base` is the foundational module and is implicitly required by every module.
* Modules provide:
  * **Reliable configuration:** dependencies are declared and checked when the module graph is resolved.
  * **Strong encapsulation:** packages are inaccessible unless explicitly exported or opened.
  * **Explicit dependencies:** module boundaries make the dependency graph visible to tools and the runtime.
  * **Scalability:** only required modules need to be present/resolved.
* A module can contain packages, resources, classes, and possibly a main class. A package belongs to at most one resolved named module.

### B. `module-info.java` Overview
* `module-info.java` is placed at the **root of the module source directory**, not inside a package.
* Basic form:
  ```java
  module com.example.app {
      requires java.logging;
      exports com.example.app;
  }
  ```
* Directive summary:
  * `requires` — this module reads another module.
  * `requires transitive` — this module reads the other module, and any module reading this module also reads the other module.
  * `requires static` — dependency is required at compile time but optional at runtime.
  * `exports` — makes a package available to all modules (and to the unnamed module at runtime).
  * `exports ... to` — qualified export to named modules only.
  * `opens` — allows deep reflection on a package at runtime, without granting normal compile-time access.
  * `opens ... to` — qualified deep reflection access only to named modules.
  * `uses` — declares a service this module consumes with `ServiceLoader`.
  * `provides ... with` — declares a service implementation this module supplies.
* An **open module** (`open module m { ... }`) opens all packages for deep reflection, but does **not** export them for ordinary compilation.
* Module directives are separated by semicolons; module names are conventionally dot-separated identifiers (for example `com.example.app`) and should avoid terminal digits/version-like suffixes.

### C. Module Path versus Classpath
| Feature | Module path (`--module-path` / `-p`) | Classpath (`-cp` / `--class-path`) |
| :--- | :--- | :--- |
| Unit | Named modules (modular JARs/exploded modules) and automatic modules | Unnamed module (all classpath classes/resources) |
| Descriptor used | `module-info.class` or automatic-module derivation | `module-info.class` ignored for classpath loading |
| Dependencies | Declared with `requires`; checked during resolution | No module dependency declarations |
| Encapsulation | Only exported packages are normally accessible | All public classes in packages are classpath-accessible |
| Services | Declarative `uses` / `provides` | `META-INF/services` provider configuration |
| Command to run | `java --module-path ... --module ...` | `java -cp ... Main` |

* Putting a **modular JAR on the classpath** ignores its module descriptor for loading: its classes are treated as part of the unnamed module. The same JAR placed on the module path is loaded as a named module.
* Putting a **plain JAR on the module path** turns it into an **automatic module** (see Chapter 12 types-of-modules notes).
* The classpath does not become a module; all classpath classes belong to the unnamed module of their class loader.

### D. Readability, Exports, and Encapsulation
* **Readability (`requires`):** A named module can access types in another named module only if it reads that module. Reading is established by `requires`, an implied `requires transitive`, or command-line additions such as `--add-reads`.
* **Exports (`exports`):** A package is accessible to other modules only if it is exported (unqualified or qualified to that reader). A module may read another module but still be unable to use its non-exported packages.
* **Qualified exports:** `exports com.api to com.consumer;` grants access only to `com.consumer` (and not to other modules).
* **Opens:** `opens` is for deep reflection (`setAccessible(true)` etc.). It does not make a package usable for ordinary compile-time access; `exports` is still required for that.
* **Open module:** `open module m { }` opens all packages without individual `opens` directives. An `opens` directive inside an open module is a compile error.
* **Transitive readability:** If `A requires transitive B`, then any module requiring `A` also reads `B`. This is used when `A` exposes `B` types in its public API.
* **Self-access:** A module always reads itself; `requires` of itself is not allowed/redundant. All modules implicitly require `java.base`.
* **No cycles:** The module graph must be acyclic; cyclic `requires` causes a compile-time error.

### E. Compiling, Packaging, and Running a Module
* Compile a single module whose sources live in `src/com.example.app/`:
  ```text
  javac -d out --module-source-path src --module com.example.app
  ```
* Compile several modules in one source tree:
  ```text
  javac -d out --module-source-path src --module com.example.app,com.example.lib
  ```
* `--module` requires an output directory (`-d`) and `--module-source-path` for multi-module source trees.
* Package an exploded module output into a modular JAR:
  ```text
  jar --create --file mods/com.example.app.jar \
      --main-class com.example.app.Main -C out/com.example.app .
  ```
* Run a module (the main class can come from the JAR's `Main-Class`/`--main-class`):
  ```text
  java --module-path mods --module com.example.app
  java -p mods -m com.example.app/com.example.app.Main
  ```
* `java -cp mods/com.example.app.jar com.example.app.Main` also runs the class, but without module semantics; the classes are loaded in the unnamed module.

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `module com.example.app { exports com.example.app; }` with matching package | **Compiles** | Valid module declaration and package. |
| `module com.example.app { exports com.missing.pkg; }` | **Compiler Error** | Exported package is empty or does not exist. |
| `module m { requires missing.module; }` without module available | **Compiler Error** | Module not found. |
| Module A `requires` B and B `requires` A | **Compiler Error** | Cyclic dependence in module graph. |
| `open module m { opens p; }` | **Compiler Error** | `opens` is only allowed in a strong (non-open) module. |
| `module m { opens missing.pkg; }` | **Compiles with warning** on JDK 21 when package is missing/empty | `opens` does not grant compile-time access; javac warns about empty/nonexistent package. |
| Module A exports `com.api` and B `requires A` but does not access it | **Valid** | Export only makes package accessible; B still needs a type reference to observe it. |
| Module A does not export `com.internal`; B `requires A` and accesses `com.internal.Type` | **Compiler Error** | `package com.internal is not visible (package com.internal is declared in module A, which does not export it)`. |
| Module B has `requires A`, package `com.api` is exported, but `requires transitive` missing on A for a third module C needing B's public API type from A | **Compiler Error in C** | C does not read A unless A's dependency is transitive or C requires A directly. |
| Run `java --module-path out -m com.example.app` when `com.example.app` has no `Main-Class` and no `/Main` supplied | **Runtime/Launcher Error** | Launcher needs `--module module/mainClass` or a main-class attribute. |
| Run modular JAR on classpath with `java -cp app.jar com.example.app.Main` | **Valid output**, class is in **unnamed module** | Module descriptor is ignored on the classpath; `getModule().isNamed()` is `false`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Basic Module and Main Class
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
        System.out.println("Hello from module"); // Hello from module
    }
}
// Compile/run:
// javac -d out --module-source-path src --module com.example.app
// java --module-path out --module com.example.app/com.example.app.Main
// Output: Hello from module
```

### B. Non-Exported Package Trap
```java
/*
src/com.example.lib/module-info.java:
module com.example.lib {
    exports com.example.lib.api;
}

src/com.example.lib/com/example/lib/internal/Secret.java:
*/
package com.example.lib.internal;

public class Secret {
    public static String value() {
        return "secret"; // value
    }
}
// Consumer module with `requires com.example.lib` attempting:
// import com.example.lib.internal.Secret;
// DOES NOT COMPILE: package com.example.lib.internal is not visible
// (package is declared in module com.example.lib, which does not export it)
```

### C. Qualified Export and Open Module
```java
/*
module com.example.api {
    exports com.example.api to com.example.consumer;
    // opens com.example.api to com.example.framework;
}

open module com.example.open {
    exports com.example.open.publicapi;
    // Opens all packages to reflection, but only publicapi is exported for
    // ordinary compilation.
    // opens com.example.open.publicapi; // DOES NOT COMPILE in an open module
}
*/
```

### D. Readability and Transitive Dependency
```java
/*
module com.example.core {
    exports com.example.core;
}

module com.example.middle {
    requires transitive com.example.core;
    exports com.example.middle;
}

module com.example.app {
    requires com.example.middle;
}
// com.example.app reads com.example.middle AND com.example.core.
// Without `transitive`, app could not use com.example.core types through
// middle's public API unless app also declared `requires com.example.core`.
*/
```

### E. Module vs Classpath Runtime Reflection
```java
public class ModuleStatusDemo {
    public static void main(String[] args) {
        Module module = ModuleStatusDemo.class.getModule();
        System.out.println(module.isNamed()); // false on classpath; true when run as a named module
        System.out.println(module.getName()); // null on classpath; module name when named
    }
}
```
