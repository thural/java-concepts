# Multiple Modules (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: multi-module source trees, inter-module dependencies, readability, transitive and optional requires, graph resolution, cycles, split packages, and module-path errors.

---

## 1. Core Concepts & Exam Rules

### A. Multi-Module Source Tree
```text
src/
  com.example.core/
    module-info.java
    com/example/core/Core.java
  com.example.middle/
    module-info.java
    com/example/middle/Middle.java
  com.example.app/
    module-info.java
    com/example/app/Main.java
```
* Each top-level directory under `--module-source-path` is one module named by that directory; the directory name must match the module name in `module-info.java`.
* Compile several modules together by listing them after `--module`:
  ```text
  javac -d out --module-source-path src \
      --module com.example.core,com.example.middle,com.example.app
  ```
* The output directory preserves one subdirectory per module:
  ```text
  out/com.example.core/...
  out/com.example.middle/...
  out/com.example.app/...
  ```
* A module may be compiled separately after its dependencies are compiled or packaged and supplied on `--module-path`:
  ```text
  javac -d out --module-source-path src --module com.example.app \
      --module-path mods
  ```

### B. Direct Dependencies and Readability
* `requires com.example.core;` makes this module **read** `com.example.core` and causes the dependency to be resolved when this module is resolved.
* A module does **not** automatically read every module present on the module path; it reads only itself, `java.base`, and modules reachable through explicit/implied `requires` (plus command-line additions).
* A module may read another module yet still fail to access a package if that package is not exported.
* Compile error examples:
  * Missing dependency: `module not found: com.example.lib`.
  * Accessing non-exported package: `package ... is not visible (package ... is declared in module ..., which does not export it)`.
  * Reading a package from two modules (split package): `module app reads package same from both m1 and m2`.

### C. `requires transitive` and Implied Readability
```java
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
```
* Because `middle` uses `requires transitive core`, any module requiring `middle` (here `app`) **also reads** `core`.
* Use `requires transitive` when a module exposes types from another module in its own public API; callers then need the dependency without restating it.
* `requires transitive` implies an ordinary `requires` for the declaring module as well.
* Without `transitive`, `app` cannot access `com.example.core` types unless it adds `requires com.example.core` itself (or another path grants readability).

### D. `requires static`
* `requires static com.example.optional;` means the dependency is required at **compile time** but optional at **runtime**.
* At compile time, the optional module must still be resolvable (for example on `--module-path` or in the compilation); otherwise `javac` reports `module not found`.
* At runtime, if the optional module is absent, the application can still launch as long as it does not actually execute code that needs the missing optional class. Accessing that class can throw `NoClassDefFoundError`.
* If the optional module is present on the module path but is not otherwise resolved, it may still be absent from the runtime module graph; `--add-modules com.example.optional` makes it a root module when needed.
* `requires static transitive` (both modifiers are permitted) also implies readability for modules reading this module when the optional module is present/resolved.

### E. Module Resolution and Root Modules
* The runtime starts from one or more **root modules** and resolves their `requires` dependencies transitively to build the **module graph**.
* With `java --module-path mods --module main.mod`, `main.mod` is a root module.
* Other ways modules become roots:
  * `--add-modules m1,m2` adds named root modules.
  * `--add-modules ALL-MODULE-PATH` adds all modules found on the module path.
  * `--add-modules ALL-DEFAULT` adds default JDK modules when running on the classpath.
  * Service provider modules can be bound/resolved when a service is used.
* Modules on the module path that are not reachable from a root (and not needed as service providers) are not resolved; they are not readable just because their JAR sits in the directory.
* `--limit-modules` restricts the observable module universe. If a required module is excluded, resolution fails.
* Runtime error for a missing required module:
  `java.lang.module.FindException: Module X not found, required by Y` (launcher/boot layer failure).
* `--show-module-resolution` prints module graph resolution; `--validate-modules` validates module path entries for conflicts such as split packages.
* Module graph cycles are invalid. `javac` reports `cyclic dependence involving ...`; a runtime layer cannot resolve a cycle either.
* Duplicate module names on the module path should be avoided; resolution expects unambiguous module names/versions.

### F. Split Packages
* A **split package** is the same package name present in two different modules.
* The Java module system forbids a module graph where a package is claimed by two resolved modules.
* Failure modes:
  * If a module requires both modules that contain the same package, compilation fails with a message such as `module app reads package same from both m1 and m2`.
  * If both modules are resolved as roots at runtime, layer creation fails with `LayerInstantiationException: Package same in both module m2 and module m1`.
  * `java --validate-modules` reports `contains same conflicts with module ...` and a validation failure.
* Split packages are common when migrating legacy classpath applications; they must be fixed (merge, move, or keep one side on classpath) before both become named modules.

### G. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `app requires middle`, `middle requires transitive core`; app uses `core` type | **Compiles and runs** | Implied readability gives app access to core. |
| `app requires middle`, `middle requires core` (not transitive); app uses core type without requiring core | **Compiler Error** | `package ... is not visible`; app does not read core. |
| `middle requires transitive core`; middle itself uses core type | **Compiles** | `transitive` still includes a normal dependency for middle. |
| `requires` cycle between two modules | **Compiler Error** | `cyclic dependence involving ...`. |
| Module requires `missing.mod` not on module/module-source path | **Compiler Error** | `module not found: missing.mod`. |
| Run main module requiring `missing.mod` absent at runtime | **Runtime/Launcher Error** | `FindException: Module missing.mod not found, required by ...`. |
| `requires static opt.mod` compiled with opt.mod available, run without opt.mod and without using its classes | **Valid output:** runs normally | Optional runtime dependency absent; unused classes are not loaded. |
| Same `requires static opt.mod`, run without opt.mod and execute code accessing `opt.Util` | **Runtime Error** | `NoClassDefFoundError: opt/Util`. |
| Same `requires static opt.mod`, opt.mod JAR on module path but not added/resolved, execute `opt.Util` | **Runtime Error** | Optional module is not resolved merely by being on module path; use `--add-modules opt.mod`. |
| Two modules export/contain same package and a third module requires both | **Compiler Error** | Module reads package from both modules (split package). |
| Two modules containing same package both added as roots at runtime | **Runtime Error** | `LayerInstantiationException: Package same in both module ...`. |
| Module exists on module path but is not required/reachable from roots | **Not resolved; inaccessible** | Module must be reachable from a root, added with `--add-modules`, or bound as a service provider. |
| `java --show-module-resolution ...` | **Valid diagnostic output** | Prints resolved module graph to stderr while running. |
| `java --module-path out --validate-modules` when split package exists | **Runtime/tool error** | Reports module conflict and `Validation of module path failed`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Three-Module Transitive Dependency
```java
/*
src/com.example.core/module-info.java:
module com.example.core {
    exports com.example.core;
}

src/com.example.core/com/example/core/Core.java:
*/
package com.example.core;

public class Core {
    public static String value() {
        return "core"; // core
    }
}
```
```java
/*
src/com.example.middle/module-info.java:
module com.example.middle {
    requires transitive com.example.core;
    exports com.example.middle;
}

src/com.example.middle/com/example/middle/Middle.java:
*/
package com.example.middle;

import com.example.core.Core;

public class Middle {
    public static String value() {
        return "middle+" + Core.value(); // middle+core
    }
}
```
```java
/*
src/com.example.app/module-info.java:
module com.example.app {
    requires com.example.middle;
    // No explicit requires com.example.core is needed because middle
    // requires it transitively.
}

src/com.example.app/com/example/app/Main.java:
*/
package com.example.app;

import com.example.core.Core;
import com.example.middle.Middle;

public class Main {
    public static void main(String[] args) {
        System.out.println(Middle.value()); // middle+core
        System.out.println(Core.value()); // core
    }
}
// javac -d out --module-source-path src \
//     --module com.example.core,com.example.middle,com.example.app
// java --module-path out --module com.example.app/com.example.app.Main
// Output:
// middle+core
// core
```

### B. Missing `transitive` Trap
```java
/*
module com.example.middle {
    requires com.example.core;
    exports com.example.middle;
}

module com.example.app {
    requires com.example.middle;
    // import com.example.core.Core; // DOES NOT COMPILE:
    // package com.example.core is not visible
    // (package com.example.core is declared in module com.example.core,
    //  but module com.example.app does not read it)
}
*/
```

### C. Cyclic Dependency Trap
```java
/*
module com.example.a {
    requires com.example.b;
}

module com.example.b {
    requires com.example.a;
}
// DOES NOT COMPILE:
// cyclic dependence involving com.example.a
// cyclic dependence involving com.example.b
*/
```

### D. `requires static` Optional Runtime Dependency
```java
/*
module com.example.opt {
    exports com.example.opt;
}

module com.example.app {
    requires static com.example.opt;
}

com.example.opt/com/example/opt/Util.java:
package com.example.opt;
public class Util {
    public static String value() { return "optional"; }
}

com.example.app/com/example/app/Main.java:
package com.example.app;
public class Main {
    public static void main(String[] args) {
        System.out.println("started");
        if (args.length > 0) {
            System.out.println(com.example.opt.Util.value());
        }
    }
}
*/
// Runtime without opt JAR and no argument:
// started
// Runtime without opt JAR with argument:
// started
// NoClassDefFoundError: com/example/opt/Util
// Runtime with opt JAR on module path plus --add-modules com.example.opt:
// started
// optional
```

### E. Split Package Conflict
```java
/*
module com.example.one {
    exports same;
}
// package same contains A.java

module com.example.two {
    exports same;
}
// package same contains B.java
*/
// If another module requires both:
// DOES NOT COMPILE:
// module com.example.three reads package same from both com.example.one and com.example.two
//
// If both are resolved as root modules at runtime:
// LayerInstantiationException: Package same in both module com.example.two and module com.example.one
```
