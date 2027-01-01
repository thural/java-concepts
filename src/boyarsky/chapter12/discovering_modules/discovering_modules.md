# Discovering Modules (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: `jar --describe-module`, `java --describe-module`, `java --list-modules`, `jdeps`, `jmod`, module resolution diagnostics, and module descriptors.

---

## 1. Core Concepts & Exam Rules

### A. Inspecting Module Descriptors
* The `java` launcher can describe a module visible to the runtime:
  ```text
  java --describe-module java.sql
  java --module-path mods --describe-module com.example.app
  java -p mods --describe-module com.example.app
  ```
* The `jar` tool can describe the module in a modular or non-modular JAR without running it:
  ```text
  jar --describe-module --file mods/com.example.app.jar
  jar -d -f mods/com.example.app.jar
  ```
* Typical descriptor output includes:
  * Module name and artifact location (for `java --describe-module`).
  * `exports` directives.
  * `requires` directives (with `transitive`, `static`, or `mandated`).
  * `opens`, `uses`, `provides` directives when present.
  * For an executable modular JAR: `main-class ...`.
  * For a non-modular JAR: `No module descriptor found. Derived automatic module.` followed by the automatic module name/version and `requires java.base mandated`.
* `jar --describe-module` on a non-modular JAR shows the derived automatic module name; it does not create a descriptor or modify the JAR.
* `java --describe-module` can describe system modules (`java.base`, `java.sql`, `java.logging`, etc.) and modules on `--module-path`.

### B. Listing and Validating Modules
* `java --list-modules` lists observable system modules (and modules on `--module-path` when supplied):
  ```text
  java --list-modules
  java --module-path mods --list-modules
  ```
* System modules are shown as `moduleName@version`; modules loaded from the module path are shown with a location such as `com.example.app file:///.../com.example.app.jar`.
* `java --validate-modules` checks the module path for conflicts, such as split packages or duplicate/invalid modules. It exits non-zero on failure.
* `java --show-module-resolution` prints the resolved module graph while running an application:
  ```text
  java --module-path mods --show-module-resolution -m com.example.app
  ```
  Output shows root modules and why each dependency is resolved.
* `java --describe-module` and `--list-modules` inspect descriptors; they do not execute or compile code.

### C. `jdeps` — Java Dependency Analysis
* `jdeps` analyzes class/JAR dependencies and maps them to packages/modules.
* Common options:
  | Command | Purpose |
  | :--- | :--- |
  | `jdeps app.jar` | Default package-level dependency report. |
  | `jdeps -s app.jar` | Summary of dependencies by module/JAR. |
  | `jdeps --list-deps app.jar` | List dependent modules. |
  | `jdeps --print-module-deps app.jar` | Print a comma-separated module dependency list. |
  | `jdeps --jdk-internals app.jar` | Report use of JDK internal APIs (for migration). |
  | `jdeps --generate-module-info outdir lib.jar` | Generate a suggested `module-info.java` for a non-modular JAR. |
  | `jdeps --generate-open-module outdir lib.jar` | Generate an open module declaration (useful when deep reflection is needed). |
  | `jdeps --module-path mods --check module` | Check module dependencies/visibility in a modular context. |
* `jdeps --print-module-deps` prints a compact comma-separated list such as `java.base,java.logging`.
* `jdeps --generate-module-info` creates `<outdir>/<module-name>/module-info.java` with inferred `requires` and `exports`.
* `jdeps --generate-module-info` rejects an already modular JAR:
  `Error: app.jar is a modular JAR file that cannot be specified with the --generate-module-info option`.
* `jdeps --jdk-internals` is used when migrating applications that use `sun.*`/`jdk.internal.*` APIs; such access often requires replacements or command-line `--add-exports`/`--add-opens` workarounds.
* `jdeps` analyzes bytecode/class references; it does not execute the code. Dependencies used only via reflection may require additional manual review.

### D. `jmod` — JMOD Files
* JMOD is the JDK module archive format used to package JDK modules and to build custom runtime images with `jlink`.
* JDK modules are shipped as `$JAVA_HOME/jmods/*.jmod` in a full JDK.
* `jmod` operations:
  | Command | Purpose |
  | :--- | :--- |
  | `jmod create --class-path out mods/lib.jmod` | Create a JMOD from an exploded module directory (must contain `module-info.class`). |
  | `jmod describe mods/lib.jmod` | Print module descriptor information. |
  | `jmod list mods/lib.jmod` | List entries (for example `classes/module-info.class`, `classes/...`). |
  | `jmod extract mods/lib.jmod --dir extracted` | Extract JMOD contents. |
  | `jmod hash mods/lib.jmod` | Record hashes for tied modules (advanced packaging). |
* `jmod create` requires `module-info.class`; creating from a plain class directory without a descriptor fails with `module-info.class not found`.
* A JMOD file is **not** accepted as a module on the `java` module path:
  `java --module-path mods -m module/Main` with only `lib.jmod` reports `FindException: Module ... not found`. Use modular JARs or exploded module directories with `java`; use JMOD files with `jlink`.
* `jlink --module-path mods --add-modules module --output image` can link a runtime image from JMOD files (plus JDK system modules); the resulting `image/bin/java` runs the linked program.
* `jmod` and `jar` are distinct: JAR (`.jar`) is the standard modular/automatic/classpath library format; JMOD (`.jmod`) is a JDK link-time artifact format.

### E. Module Descriptor API Essentials
* `java.lang.module.ModuleFinder`, `ModuleReference`, `ModuleDescriptor`, and `ModuleLayer` allow programmatic module discovery/inspection.
* `ModuleFinder.of(path...)` finds modules in directories/JARs; `ModuleFinder.ofSystem()` finds system modules.
* `ModuleDescriptor` accessors include:
  * `name()`, `version()` (optional), `isAutomatic()`, `isOpen()`
  * `requires()`, `exports()`, `opens()`, `uses()`, `provides()`
  * `mainClass()` returns `Optional<String>`.
* `ModuleLayer.boot().findModule(name)` looks in the boot layer; `ModuleLayer.boot().modules()` returns resolved boot modules.
* A module descriptor for an automatic module reports `isAutomatic() == true`; automatic modules have no explicit directive declarations, though all packages behave as exported/opened at runtime.

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `jar --describe-module --file app.jar` where app.jar contains `module-info.class` | **Valid output** | Prints module name, `exports`, `requires` (including `requires java.base mandated`), and `main-class` if present. |
| `jar --describe-module --file plain.jar` with no `module-info.class` | **Valid output** | `No module descriptor found. Derived automatic module.` and derived automatic module name. |
| `java --describe-module java.sql` | **Valid output** | Prints `java.sql@<version>`, exports, requires (including transitive), and uses. |
| `java --module-path mods --describe-module com.example.app` | **Valid output** | Prints module descriptor and artifact path. |
| `java --list-modules` | **Valid output** | Lists system modules and modules added via module path. |
| `java --module-path mods --list-modules` | **Valid output** | Includes module-path modules with their file locations. |
| `java --show-module-resolution -m com.example.app` | **Valid diagnostic output** | Prints resolution trace/root module information while running. |
| `java --module-path mods --validate-modules` with split package | **Tool/runtime failure** | Reports package conflict between modules and exits non-zero. |
| `jdeps --print-module-deps app.jar` | **Valid output** | Prints comma-separated module names, e.g. `java.base,java.logging`. |
| `jdeps -s app.jar` | **Valid output** | Prints summary lines such as `com.example.app -> java.base`. |
| `jdeps --list-deps app.jar` | **Valid output** | Lists each dependent module on its own line. |
| `jdeps --generate-module-info out lib.jar` where lib.jar is non-modular | **Valid output/file** | Writes `out/lib/module-info.java` with inferred `requires` and `exports`. |
| `jdeps --generate-module-info out modular.jar` | **Error** | Cannot generate descriptor for an already modular JAR. |
| `jmod create --class-path plainclasses mods/lib.jmod` with no `module-info.class` | **Error** | `module-info.class not found`. |
| `jmod create --class-path out mods/lib.jmod` after compiling a module | **Valid** | Creates JMOD archive containing `classes/module-info.class`. |
| `jmod describe mods/lib.jmod` | **Valid output** | Prints module name, exports/requires, etc. |
| `jmod list mods/lib.jmod` | **Valid output** | Lists `classes/module-info.class` and class entries. |
| `java --module-path mods -m jm/jm.lib.Lib` where mods contains only `jm.jmod` | **Runtime/Launcher Error** | `FindException: Module jm not found`; JMOD is not run directly on the module path. |
| `jlink --module-path mods --add-modules jm --output img` using a JMOD | **Valid** | Builds a linked runtime image containing the module. |
| `ModuleFinder.ofSystem().find("java.sql")` | **Valid** | Returns a `ModuleReference` for the system module. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Inspecting a Modular JAR
```text
$ jar --create --file app.jar --main-class com.example.app.Main \
    -C out/com.example.app .
$ jar --describe-module --file app.jar
com.example.app jar:file:///.../app.jar!/module-info.class
exports com.example.app
requires java.base mandated
requires java.logging
main-class com.example.app.Main
```

### B. Inspecting an Automatic Module
```text
$ jar --describe-module --file hello-util-1.2.3.jar
No module descriptor found. Derived automatic module.

hello.util@1.2.3 automatic
requires java.base mandated
```

### C. `java` Module Diagnostics
```text
$ java --module-path mods --describe-module com.example.app
com.example.app file:///.../mods/com.example.app.jar
exports com.example.app
requires java.base mandated
requires java.logging
main-class com.example.app.Main

$ java --module-path mods --list-modules
...
java.logging@21.0.6
com.example.app file:///.../mods/com.example.app.jar
```

### D. `jdeps` Analysis and Descriptor Generation
```text
$ jdeps --print-module-deps lib.jar
java.base,java.logging

$ jdeps -s lib.jar
lib -> java.base
lib -> java.logging

$ jdeps --list-deps lib.jar
   java.base
   java.logging

$ jdeps --generate-module-info gen lib.jar
writing to gen/lib/module-info.java
```

Generated descriptor:
```java
module lib {
    requires java.logging;

    exports com.example.lib;
}
```

### E. `jmod` Packaging versus Runtime Use
```text
$ javac -d out src/jm/module-info.java src/jm/jm/lib/Lib.java
$ jmod create --class-path out mods/jm.jmod
$ jmod describe mods/jm.jmod
jm
exports jm.lib
requires java.base mandated

$ jmod list mods/jm.jmod
classes/module-info.class
classes/jm/lib/Lib.class

$ java --module-path mods -m jm/jm.lib.Lib
Error occurred during initialization of boot layer
java.lang.module.FindException: Module jm not found

$ jlink --module-path mods --add-modules jm --output img
$ img/bin/java -m jm/jm.lib.Lib
jmod main
```

### F. Programmatic Module Discovery
```java
import java.lang.module.ModuleDescriptor;
import java.lang.module.ModuleFinder;
import java.lang.module.ModuleReference;
import java.util.Optional;

public class ModuleApiDemo {
    public static void main(String[] args) {
        ModuleFinder system = ModuleFinder.ofSystem();
        Optional<ModuleReference> sql = system.find("java.sql");
        ModuleDescriptor descriptor = sql.orElseThrow().descriptor();

        System.out.println(descriptor.name()); // java.sql
        System.out.println(descriptor.isAutomatic()); // false
        System.out.println(descriptor.isOpen()); // false

        boolean hasLogging = descriptor.requires().stream()
            .anyMatch(r -> r.name().equals("java.logging"));
        System.out.println(hasLogging); // true (name match; transitive in JDK 21)
    }
}
// Output:
// java.sql
// false
// false
// true
```
