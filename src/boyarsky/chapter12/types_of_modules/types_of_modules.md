# Types of Modules (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: named explicit modules, automatic modules, unnamed module, module path versus classpath behavior, and automatic module naming.

---

## 1. Core Concepts & Exam Rules

### A. Three Kinds of Modules
| Type | How it is created/loaded | Descriptor | Named? | Key behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Named explicit module** | Modular JAR or exploded module directory on the module path with `module-info.class` | Explicit `ModuleDescriptor` from `module-info.java` | Yes | Strict `requires`, `exports`, `opens`, `uses`, `provides` rules. |
| **Automatic module** | Non-modular JAR placed on the module path | Synthesized automatic descriptor | Yes | Exports all packages, opens all packages for reflection, reads all other modules. |
| **Unnamed module** | Classes on the classpath | None; `getDescriptor()` is `null` | No (`getName()` is `null`) | All packages exported; every resolved module is readable; no module declaration. |

* A **modular JAR** can be either a named explicit module (when on the module path) or part of the unnamed module (when on the classpath). Location determines how it is loaded.
* A **plain JAR** (no `module-info.class`) on the module path becomes an **automatic module**. The same JAR on the classpath is part of the unnamed module.
* Automatic and explicit modules are both **named** modules, but only explicit modules have true module declarations.
* Every class loader has an unnamed module; the application class loader's unnamed module contains classpath classes.

### B. Named Explicit Modules
* Have `module-info.class` at the root of the modular JAR or exploded module directory.
* Directives are enforced:
  * `requires` establishes readability; missing required modules fail resolution/boot.
  * Only `exports` packages are accessible to normal compile/runtime access.
  * `opens` packages are open for deep reflection; unopened packages reject `setAccessible(true)` from other modules.
  * `uses` is required for modular consumers of `ServiceLoader` services.
  * `provides ... with` declares providers.
* Named modules are cached in the boot/module layer.
* A modular JAR placed on the classpath loses these semantics for class loading; the class is loaded in the unnamed module and `ModuleDescriptor` is not available from the class's module.

### C. Automatic Modules
* Any JAR file placed on the module path that does not contain `module-info.class` is treated as an automatic module.
* An automatic module:
  * Is a **named module** (it can be `requires`-ed by name).
  * Exports **all** its packages.
  * Opens **all** its packages for deep reflection.
  * Reads **all** other resolved modules, so it has no explicit dependency limitations.
  * Has a synthesized descriptor (`ModuleDescriptor.isAutomatic()` returns `true`).
  * Has `requires java.base mandated` shown by `jar --describe-module`; it may also have a version derived from its filename.
* Automatic modules are intended as a migration bridge, not a permanent design.
* Automatic modules can use `META-INF/services` provider configuration from the JAR; explicit modules use `provides ... with`.
* Because automatic modules export everything, strong encapsulation does not apply to their own packages; they can also read explicit modules' exported packages.
* Automatic modules do not get to declare `requires`/`exports`/`opens`; if a JAR needs explicit declarations, add `module-info.java` and repackage it.

### D. Automatic Module Naming
* If the JAR manifest contains a valid `Automatic-Module-Name` header, that value is the module name:
  ```text
  Manifest-Version: 1.0
  Automatic-Module-Name: com.acme.lib
  ```
  `jar --describe-module` then reports `com.acme.lib automatic` (with version if one is derived from the filename).
* Otherwise the name is derived from the JAR filename:
  1. Remove the `.jar` suffix.
  2. Remove a version suffix (a `-` followed by digits/version text, for example `-1.2.3`, `-1.0-SNAPSHOT`).
  3. Replace non-alphanumeric characters (for example `-`, `_`, spaces) with dots.
  4. Collapse repeated dots and remove leading/trailing dots.
  5. The resulting name must be a valid module name; otherwise resolution fails unless a valid `Automatic-Module-Name` is supplied.
* Valid examples:
  | JAR filename | Derived module name | Version |
  | :--- | :--- | :--- |
  | `hello-util-1.2.3.jar` | `hello.util` | `1.2.3` |
  | `my_lib.jar` | `my.lib` | none |
  | `foo--bar-2.0.jar` | `foo.bar` | `2.0` |
  | `plain.jar` | `plain` | none |
  | `UpperCase-1.0.jar` | `UpperCase` | `1.0` (case preserved) |
  | `a.b-c-1.0-SNAPSHOT.jar` | `a.b.c` | `1.0-SNAPSHOT` |
* `Automatic-Module-Name` is recommended for any library intended to be used as an automatic module, because otherwise its module name changes with the JAR filename.
* Placing a plain JAR with `Automatic-Module-Name` on the classpath does **not** make it a named module; classpath loading still places its classes in the unnamed module.

### E. Unnamed Module
* Classes loaded from the classpath belong to the **unnamed module** of their class loader.
* `Module.isNamed()` is `false`; `Module.getName()` is `null`; `Module.getDescriptor()` is `null`.
* The unnamed module:
  * Exports all its packages.
  * Reads every resolved module.
  * Is not subject to `requires`/`uses`/`opens` declarations for classpath code.
* A named module does **not** read the unnamed module by default. If a named module must access classpath classes, it must be granted readability with `--add-reads <module>=ALL-UNNAMED` (and relevant packages exported by unnamed are accessible).
* Classpath code cannot read a named module that is not resolved; additional modules may need `--add-modules` or another resolution path.
* `META-INF/services` files are used for classpath service providers; modular `uses`/`provides` declarations are not available to the unnamed module.

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Modular JAR on module path via `java --module-path mods -m app/...` | **Named explicit module** | `getModule().isNamed()` true; `Descriptor.isAutomatic()` false. |
| Same modular JAR on classpath via `java -cp app.jar app.Main` | **Unnamed module** | `getModule().isNamed()` false; `getName()` null; descriptor ignored. |
| Plain JAR on module path required by explicit module | **Automatic module** | `isNamed()` true; `Descriptor.isAutomatic()` true. |
| Plain JAR on classpath | **Unnamed module** | Classpath classes have `getName() == null`. |
| `module app { requires hello.util; }` with `hello-util-1.2.3.jar` on module path | **Compiles/runs** | Filename derives automatic module name `hello.util`. |
| `module app { requires hello.util; }` with `hello-util-1.2.3.jar` on classpath only | **Compiler Error** | `module not found: hello.util`; classpath JAR is unnamed, not module `hello.util`. |
| Plain JAR with manifest `Automatic-Module-Name: com.acme.lib` on module path | **Automatic module `com.acme.lib`** | Manifest name overrides filename derivation. |
| Plain JAR `UpperCase-1.0.jar` on module path | **Automatic module `UpperCase` version `1.0`** | Case is preserved; version stripped from module name. |
| Plain JAR `my_lib.jar` on module path | **Automatic module `my.lib`** | Non-alphanumeric `_` becomes dot. |
| Plain JAR `foo--bar-2.0.jar` on module path | **Automatic module `foo.bar` version `2.0`** | Repeated separators collapse; version removed from name. |
| Automatic module accesses non-exported package of explicit module | **Runtime Error** | Automatic module can read the explicit module, but the package is not exported; normal access fails with `IllegalAccessError` unless exported or `--add-exports` is used. |
| Reflection into package of an automatic module | **Allowed** | Automatic module opens all packages. |
| Reflection into unopened package of explicit module | **Runtime Error** | `InaccessibleObjectException` unless `opens`/open module/`--add-opens`. |
| Explicit module tries to `requires` the unnamed module by name | **Compiler Error/Invalid** | Unnamed module has no name and cannot be the target of `requires`; use `--add-reads ...=ALL-UNNAMED` if needed. |
| `Class.forName("com.example.Main").getModule().getDescriptor()` for class loaded from classpath | **NullPointerException if dereferenced** | `getDescriptor()` returns `null` for the unnamed module. |
| `jar --describe-module --file nonmodular.jar` | **Valid output** | Reports derived automatic module (`... automatic`) instead of descriptor details. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Explicit Module Status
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
        Module module = Main.class.getModule();
        System.out.println(module.isNamed()); // true
        System.out.println(module.getName()); // com.example.app
        System.out.println(module.getDescriptor().isAutomatic()); // false
    }
}
// java --module-path mods -m com.example.app/com.example.app.Main
// Output:
// true
// com.example.app
// false
```

### B. Classpath Ignores the Module Descriptor
```java
public class CheckClasspathModule {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = Class.forName("com.example.app.Main");
        Module module = clazz.getModule();
        System.out.println(module.isNamed()); // false
        System.out.println(module.getName()); // null
        System.out.println(module.getDescriptor()); // null
    }
}
// Run with the modular JAR on the classpath:
// java -cp checkcp:mods/com.example.app.jar CheckClasspathModule
// Output:
// false
// null
// null
```

### C. Automatic Module Used by an Explicit Module
```java
/*
Build a plain JAR with manifest:
Automatic-Module-Name: com.acme.util

com/acme/util/Util.java:
package com.acme.util;
public class Util {
    public static String hi() { return "auto-hi"; }
}

src/app.mod/module-info.java:
module app.mod {
    requires com.acme.util;
}

src/app.mod/app/Main.java:
*/
package app;

public class Main {
    public static void main(String[] args) {
        System.out.println(com.acme.util.Util.hi()); // auto-hi
        Module module = com.acme.util.Util.class.getModule();
        System.out.println(module.getName()); // com.acme.util
        System.out.println(module.isNamed()); // true
        System.out.println(module.getDescriptor().isAutomatic()); // true
    }
}
// Compile/run with lib.jar (the plain JAR) on module path:
// javac --module-path lib.jar -d appout $(find src -name '*.java')
// java --module-path appout:lib.jar -m app.mod/app.Main
// Output:
// auto-hi
// com.acme.util
// true
// true
```

### D. Automatic Module Without `Automatic-Module-Name`
```text
hello-util-1.2.3.jar  -> jar --describe-module --file hello-util-1.2.3.jar
No module descriptor found. Derived automatic module.

hello.util@1.2.3 automatic
requires java.base mandated

my_lib.jar             -> my.lib automatic
foo--bar-2.0.jar       -> foo.bar@2.0 automatic
plain.jar              -> plain automatic
UpperCase-1.0.jar      -> UpperCase@1.0 automatic
a.b-c-1.0-SNAPSHOT.jar -> a.b.c@1.0-SNAPSHOT automatic
```

### E. Automatic Module Reads All Modules
```java
/*
module auto.consumer {
    // no requires directives needed (automatic modules have no declaration)
}
// A class in an automatic module can read and use public/exported API of a
// named explicit module; at runtime, Module.canRead(...) is true for other
// resolved modules. However, automatic modules still cannot access packages
// that the explicit module does not export.
*/
```

### F. Named Module Cannot Require Unnamed Module
```java
/*
module com.example.app {
    // requires unnamed; // DOES NOT COMPILE: unnamed module has no name
}
// To let a named module read classpath classes:
// java --add-reads com.example.app=ALL-UNNAMED ...
*/
```
