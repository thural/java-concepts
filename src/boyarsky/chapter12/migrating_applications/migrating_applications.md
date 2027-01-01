# Migrating Applications (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: top-down and bottom-up migration, automatic modules as a bridge, split packages, cycles, reflection, `jdeps` migration support, and module-path escape hatches.

---

## 1. Core Concepts & Exam Rules

### A. Migration Strategies
* **Top-down migration:** start with the highest-level application and migrate downward:
  1. Convert the application to a named module.
  2. Place existing dependency JARs on the module path as **automatic modules**.
  3. `requires` their automatic module names.
  4. Gradually convert dependencies to explicit modules and update `requires`/exports.
  * Top-down is often easier because automatic modules export/open everything and read all modules, so unmigrated libraries are immediately usable.
* **Bottom-up migration:** start with leaf libraries at the bottom of the dependency graph and migrate upward:
  1. Convert low-level libraries to explicit modules first and test them independently.
  2. Keep the application on the classpath while dependencies are modularized.
  3. Convert the application last.
  * Bottom-up gives cleaner dependency boundaries early but is often more work for the application side while mixed module-path/classpath access is needed.
* Either strategy should preserve behavior at each step; tests should run after each conversion.

### B. Preparing to Migrate
* Analyze dependencies:
  ```text
  jdeps --print-module-deps app.jar
  jdeps --list-deps app.jar
  jdeps --jdk-internals app.jar
  ```
* Find and replace JDK-internal API usage reported by `jdeps --jdk-internals`; command-line `--add-exports` is a temporary workaround, not a permanent fix.
* Generate a draft module descriptor for a non-modular library:
  ```text
  jdeps --generate-module-info gen lib.jar
  ```
  Review the generated `module-info.java`: it may miss reflective/service dependencies and may export every package. Tighten exports and add `opens`/`provides`/`uses` as needed.
* Add `Automatic-Module-Name` to dependency JAR manifests before modularizing them if their names must be stable:
  ```text
  Automatic-Module-Name: com.acme.lib
  ```
* Decide package exports carefully; convert internal packages to non-exported where possible after fixing consumers.
* Add `module-info.java` to each modular component, then compile and test with the module path.
* Requested module names in `requires` must match explicit module names or automatic module names derived from JAR filenames/`Automatic-Module-Name`.

### C. Common Migration Obstacles
* **Split packages:** two dependency JARs contain the same package. They cannot both be resolved as named modules. Fix by merging/relocating packages or keeping one dependency outside the named module graph until resolved.
* **Cycles:** explicit modules cannot have cyclic `requires`. Automatic modules do not declare their dependencies, so cycles between libraries may be hidden until one/both become explicit; refactor to break the cycle.
* **Encapsulation / non-exported packages:** code that happened to access public classes in internal packages fails to compile once the dependency is modular and does not export that package. Prefer library exports or move to public API; as a temporary escape use `--add-exports`.
* **Deep reflection:** `setAccessible(true)` into another module's non-open package fails with `InaccessibleObjectException`. Use `opens`/`open module` in the target library, or temporary `--add-opens` for the runtime.
* **JDK internal APIs:** `--illegal-access` was removed in JDK 17. Code using JDK internals must migrate to public APIs; `--add-opens`/`--add-exports` can be temporary bridges for specific modules/packages.
* **Services:** convert `META-INF/services` providers to `provides ... with` and add `uses` to consumers when modules become explicit. When using `ServiceLoader` in a named consumer, missing `uses` causes `ServiceConfigurationError`.
* **Frameworks/scanning:** frameworks that scan packages or construct classes reflectively may need `opens` directives or `open module` declarations.
* **Classpath code in a mixed setup:** named modules do not read the unnamed module by default. Use `--add-reads <module>=ALL-UNNAMED` temporarily when a named module must access remaining classpath classes.

### D. Module-Path Escape Hatches and Options
| Option | Syntax | Effect |
| :--- | :--- | :--- |
| `--add-modules` | `--add-modules m1,m2` | Adds named modules to the root set so they are resolved. Special tokens include `ALL-MODULE-PATH`, `ALL-DEFAULT`, `ALL-SYSTEM`. |
| `--limit-modules` | `--limit-modules java.base,...` | Limits observable modules; useful for testing/trimming. Required modules must remain observable. |
| `--add-exports` | `--add-exports source.mod/pkg=target.mod[,target.mod...]` | Grants compile-time and runtime access to public types in a non-exported package. Target can be `ALL-UNNAMED`. Does **not** open for deep reflection. |
| `--add-opens` | `--add-opens source.mod/pkg=target.mod[,target.mod...]` | Grants runtime deep-reflection access to a package. Does **not** grant ordinary compile-time access. Runtime (`java`) option. |
| `--add-reads` | `--add-reads source.mod=target.mod[,target.mod...]` | Makes `source.mod` read `target.mod` without modifying module descriptors. Target can be `ALL-UNNAMED`. Needed at compile time (`javac`) and runtime (`java`). |
| `--patch-module` | `--patch-module module=path` | Adds classes/resources to a named module (for patching or testing). Path can be a directory/JAR; can be used at compile time and runtime. |
| `--upgrade-module-path` | `--upgrade-module-path path` | Replaces upgradeable modules (for example, newer versions of non-JDK modules) at runtime. |
| `--illegal-access=...` | Removed in JDK 17 | Ignored by JDK 21 with a warning; does not restore deep reflection into JDK internals. |

* `--add-exports`, `--add-opens`, and `--add-reads` can be supplied repeatedly for multiple packages/modules. Multiple targets can be comma-separated after `=`.
* `--add-exports` is required at **both compile time and runtime** if bytecode compiled against a non-exported package continues to access it:
  * Compile with `javac --add-exports ...`
  * Run with `java --add-exports ...`
* `--add-opens` is a runtime reflection switch; compilation against the non-exported package still needs `--add-exports` (if compiling source that directly references it) or should use public APIs.
* `--add-reads` changes readability, not visibility. The target package still must be exported to the source module.
* Escape-hatch options should be temporary. Module descriptors (`exports`, `opens`, `requires`, `provides`/`uses`) are the durable solution.
* `--add-reads` by itself does not necessarily resolve the target module into the graph; often you also need the target required/resolved (for example with `--add-modules` or `requires`).
* `--illegal-access=permit` on JDK 21 produces:
  `OpenJDK 64-Bit Server VM warning: Ignoring option --illegal-access=permit; support was removed in 17.0`.
  Deep reflection still requires `--add-opens` (or proper `opens` declarations).

### E. Migration Workflow Summary
1. Inventory dependencies and internal APIs with `jdeps`.
2. Choose top-down or bottom-up strategy.
3. Stabilize automatic module names (`Automatic-Module-Name`).
4. Convert components to explicit modules with `requires`, `exports`, `opens`, `uses`, `provides`.
5. Fix split packages and dependency cycles.
6. Replace reflection/internal API usage; add `opens` where frameworks genuinely need deep reflection.
7. Add `uses` for service consumers and `provides` for providers.
8. Verify with `javac`, `java`, `jar --describe-module`, `jdeps`, and tests; remove temporary `--add-*` options when possible.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Top-down migration: application module requires `lib.jar` on module path with derived name `lib` | **Valid** | Automatic module is named, reads all modules, exports/opens all packages. |
| Explicit module requiring plain JAR only on classpath | **Compiler Error** | `module not found: ...`; classpath JAR is part of unnamed module, not a named automatic module. |
| `jdeps --generate-module-info gen lib.jar` for non-modular JAR | **Valid output/file** | Creates `gen/lib/module-info.java` with inferred `requires`/`exports`; review/tighten manually. |
| `jdeps --generate-module-info gen app.jar` for modular JAR | **Error** | `... is a modular JAR file that cannot be specified with the --generate-module-info option`. |
| Two dependencies with split package both required/resolved | **Compiler Error or Runtime Error** | Compilation: module reads package from both modules; runtime: `LayerInstantiationException: Package ... in both module ...`. |
| Cyclic dependency between two libraries after both become explicit modules | **Compiler Error** | `cyclic dependence involving ...`; automatic modules can hide the cycle until both are explicit. |
| Named module accesses non-exported package of another named module | **Compiler Error** | `package ... is not visible`; add `exports` or temporary `--add-exports`. |
| Compile with `--add-exports` but run without it | **Runtime Error** | `IllegalAccessError: ... cannot access class ... because module ... does not export ... to module ...`. |
| Compile and run with `--add-exports source/pkg=target` | **Valid output** | Access succeeds for public members in the otherwise non-exported package. |
| Compile source referencing non-exported package using only `--add-opens` (no `--add-exports`) | **Compiler Error** | `--add-opens` is runtime reflection access, not normal compile-time visibility. |
| Deep reflection into non-opened package without `--add-opens`/`opens` | **Runtime Error** | `InaccessibleObjectException: ... does not "opens ..." to ...`. |
| Deep reflection with `--add-opens source/pkg=target` at runtime | **Valid output** | `setAccessible(true)` succeeds for the target module. |
| Named module accesses exported package of target module without `requires` | **Compiler Error** | `package ... is not visible ... does not read it`; add `requires`, or compile with `--add-reads source=target` (and resolve target). |
| Run with `--add-modules target.mod --add-reads source.mod=target.mod` | **Valid output** | Target resolved and source reads it; access succeeds. |
| Run with `--add-reads source.mod=target.mod` alone when target is not resolved | **Runtime Error** | Target module not in graph (`WARNING: Unknown module...` / `NoClassDefFoundError` or `IllegalAccessError`). |
| `--add-modules missing.mod` | **Runtime/Launcher Error** | `FindException: Module missing.mod not found`. |
| `--add-modules ALL-MODULE-PATH` | **Valid** | Resolves all modules found on the module path as roots. |
| `--limit-modules java.base` while main module requires `java.logging` | **Runtime Error** | `FindException: Module java.logging not found, required by ...`. |
| `--patch-module my.mod=patchdir` | **Valid** | Classes/resources in `patchdir` are treated as part of (added to) module `my.mod`. |
| `--illegal-access=permit` on JDK 21 | **Warning; no access granted** | Option ignored; support removed in 17. Use `--add-opens`/proper `opens` or fix code. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Top-Down Bridge with an Automatic Module
```java
/*
Legacy library compiled without module-info:
libclasses/lib/pkg/Util.java:
package lib.pkg;
public class Util {
    public static String hi() { return "legacy hi"; }
}
JAR: legacy-lib-1.0.jar (no Automatic-Module-Name)

New application module:
src/app.mod/module-info.java:
module app.mod {
    requires legacy.lib;
}

src/app.mod/app/Main.java:
*/
package app;

public class Main {
    public static void main(String[] args) {
        System.out.println(lib.pkg.Util.hi()); // legacy hi
    }
}
// The plain JAR is an automatic module named legacy.lib (from filename).
// Compile/run with it on the module path:
// javac --module-path legacy-lib-1.0.jar -d appout $(find src -name '*.java')
// java --module-path appout:legacy-lib-1.0.jar -m app.mod/app.Main
// Output:
// legacy hi
```

### B. `--add-exports` Temporary Access
```java
/*
module lib.mod { exports lib.pub; }       // lib.priv is NOT exported
module other.mod { requires lib.mod; }

other.mod/other/UsePriv.java:
package other;
public class UsePriv {
    public static void main(String[] args) {
        System.out.println(lib.priv.Priv.hi());
    }
}
*/
// Compile without --add-exports:
// DOES NOT COMPILE: package lib.priv is not visible
//   (package lib.priv is declared in module lib.mod, which does not export it)
//
// Compile with:
// javac --add-exports lib.mod/lib.priv=other.mod -d out --module-source-path src \
//       --module lib.mod,other.mod
//
// Run with the same option:
// java --module-path out --add-exports lib.mod/lib.priv=other.mod \
//      -m other.mod/other.UsePriv
// Output: priv
//
// Run without runtime --add-exports:
// IllegalAccessError: class other.UsePriv (in module other.mod) cannot access
// class lib.priv.Priv (in module lib.mod) because module lib.mod does not export
// lib.priv to module other.mod
```

### C. `--add-opens` for Deep Reflection
```java
/*
module enc.mod {
    exports e.pub;
    // e.pub is exported, but not opened for deep reflection.
}

e.pub.Thing:
package e.pub;
public class Thing {
    private String secret = "value";
    public String get() { return secret; }
}

module ref.mod { requires enc.mod; }

ref.mod/r/Main.java:
package r;
import java.lang.reflect.Field;
public class Main {
    public static void main(String[] args) throws Exception {
        Thing t = new Thing();
        Field f = Thing.class.getDeclaredField("secret");
        f.setAccessible(true);
        System.out.println(f.get(t));
    }
}
*/
// Without opens/--add-opens:
// InaccessibleObjectException: Unable to make field private java.lang.String
// e.pub.Thing.secret accessible: module enc.mod does not "opens e.pub" to module ref.mod
//
// Run with:
// java --module-path refout:enc.jar \
//      --add-opens enc.mod/e.pub=ref.mod -m ref.mod/r.Main
// Output: value
//
// Durable fixes: add `opens e.pub;` or make enc.mod an open module.
// (`open module` still needs `exports e.pub` for ordinary compile-time access.)
```

### D. `--add-reads` with Module Resolution
```java
/*
module target.mod { exports target.pkg; }
module noread.mod { }   // does not require target.mod

noread.Main:
package noread;
public class Main {
    public static void main(String[] args) {
        System.out.println(target.pkg.T.hi());
    }
}
*/
// Compile without --add-reads:
// DOES NOT COMPILE: package target.pkg is not visible
//   (package target.pkg is declared in module target.mod,
//    but module noread.mod does not read it)
//
// Compile with:
// javac --add-reads noread.mod=target.mod -d out --module-source-path src \
//       --module target.mod,noread.mod
//
// Run with target resolved and readability added:
// java --module-path out --add-modules target.mod \
//      --add-reads noread.mod=target.mod -m noread.mod/noread.Main
// Output: target
//
// Run with --add-modules target.mod but no --add-reads:
// IllegalAccessError: class noread.Main (in module noread.mod) cannot access
// class target.pkg.T (in module target.mod) because module noread.mod does not
// read module target.mod
```

### E. `--patch-module` Patching a Module
```text
# Extra class/resource source directory with the same package as module my.mod
javac --patch-module my.mod=patchsrc -d out ... 
java --module-path out --patch-module my.mod=patchclasses -m my.mod/com.example.Main
```
* `--patch-module` injects classes/resources into the named module; useful for test fixtures and temporary patches.
* Prefer updating the module source/JAR rather than shipping patch options permanently.

### F. Removed `--illegal-access`
```text
$ java --illegal-access=permit -version
OpenJDK 64-Bit Server VM warning: Ignoring option --illegal-access=permit; support was removed in 17.0
openjdk version "21.0.6" ...
```
* JDK 21 does not grant illegal reflective access to JDK internals through this option.
* Replace internal API usage or use explicit `--add-opens`/`--add-exports` for specific modules/packages as a temporary migration measure.
