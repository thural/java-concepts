# Module Declaration (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: complete `module-info.java` syntax, `requires`/`exports`/`opens`/`uses`/`provides` directives, modifiers, open modules, and declaration compile errors.

---

## 1. Core Concepts & Exam Rules

### A. `module-info.java` Structure
* A `module-info.java` file contains a single module declaration:
  ```java
  module com.example.app {
      requires java.logging;
      exports com.example.app;
  }
  ```
* It is placed at the root of the module's source tree (not inside a package), has no `package` declaration, and compiles to `module-info.class` at the root of the module output.
* Module names are dot-separated Java identifiers and are case-sensitive. Example valid names: `com.example.app`, `my.module`, `app`.
* Avoid module name components ending in digits (for example `module m1`): `javac` accepts it but emits a warning that the component should avoid terminal digits (digits can be confused with version numbers).
* Module declaration directives:
  ```text
  requires [transitive] [static] module.name;
  exports package.name [to module.name, module.name, ...];
  opens package.name [to module.name, module.name, ...];
  uses service.type;
  provides service.type with implementation.type [, implementation.type, ...];
  ```
* `requires`, `exports`, `opens`, `uses`, and `provides` are keywords inside module declarations; directives end with `;`.
* Duplicate or conflicting directives are rejected: duplicate `requires` of the same module or duplicate `exports` of the same package causes a compiler error.
* Unknown module names in `requires` are compile errors when the module is not observable; imports of types in `uses`/`provides` are not needed because fully qualified type names are used (or types can be imported in the modular compilation unit).
* An ordinary module is a **strong module**. An **open module** uses `open module name { ... }` and opens all packages for deep reflection.

### B. `requires` Variants
| Form | Meaning | Compile time | Runtime |
| :--- | :--- | :--- | :--- |
| `requires M;` | Module reads `M` | `M` must be observable | `M` must be resolved/present |
| `requires transitive M;` | Reads `M`; any module reading this module also reads `M` | `M` must be observable | Required and implied to readers |
| `requires static M;` | Reads `M` only when present; optional runtime dependency | `M` must be observable | `M` may be absent; accessing its classes can fail with `NoClassDefFoundError` |
| `requires static transitive M;` | Optional at runtime plus implied readability to readers | `M` must be observable | Optional; implied when resolved |

* `java.base` is implicitly required by every module; writing `requires java.base;` is redundant but compiles.
* Declaring `requires` twice for the same target module causes `error: duplicate requires: ...`.
* `requires` can be combined with both modifiers; both `requires static transitive M;` and `requires transitive static M;` compile.
* A module cannot require itself; module dependency cycles are compile errors (`cyclic dependence involving ...`).
* A module only reads modules established by its own `requires`/implied `requires` and command-line additions; it does not read every module on the module path automatically.
* A `requires` directive does not by itself make the dependency's packages accessible; the dependency must still export the package.

### C. `exports` Rules
* `exports com.example.api;` makes `com.example.api` accessible to **all** modules (and to the unnamed module).
* `exports com.example.api to com.example.consumer, com.example.test;` makes the package accessible only to the listed named modules.
* Exported packages must exist and contain source/class files in the module; otherwise `javac` reports:
  `error: package is empty or does not exist: ...`.
* `exports` does not imply `requires`: a consumer module still needs `requires` this module before it can use the exported package.
* `exports` only grants access to **public** types and public/protected members; non-public classes remain inaccessible.
* Qualified exports are not transitive: if module B is exported to A only, another module C cannot access that package through A.
* Exporting the same package twice or in conflicting qualified/unqualified forms is a compiler error (`duplicate or conflicting exports`).
* A module can execute its own non-exported packages internally; exports only control access from other modules.

### D. `opens` and Open Modules
* `opens com.example.model;` opens a package for **deep reflection** at runtime (for example `Field.setAccessible(true)`, frameworks, serialization). It does not grant ordinary compile-time access to the package.
* `opens com.example.model to com.example.framework;` limits deep reflection access to the listed named modules.
* `opens` on a nonexistent/empty package produces a `javac` warning (`package is empty or does not exist`) in JDK 21; it does not grant compile-time access.
* `open module com.example.app { ... }` opens **all** packages in the module for deep reflection.
* An open module may contain `requires`, `exports`, `uses`, and `provides` directives.
* `opens` is not allowed inside an open module: `open module m { opens p; }` is a compile error (`'opens' only allowed in strong modules`).
* Opening a package does **not** export it. Ordinary compile-time access to a type in another module still requires `exports`.
* At runtime, deep reflection into a non-opened package throws `InaccessibleObjectException` (when `setAccessible(true)` is attempted across modules without `opens`, `--add-opens`, or an open module).

### E. `uses` and `provides` Declarations
* `uses com.example.spi.Service;` declares that this module consumes a service using `java.util.ServiceLoader`. The service type should be accessible/exported by its owning module, and this module typically `requires` the service module.
* `provides com.example.spi.Service with com.example.impl.ServiceImpl;` declares a service provider.
* Multiple implementations can be listed:
  ```java
  provides com.example.spi.Service with
      com.example.impl.FirstImpl,
      com.example.impl.SecondImpl;
  ```
* Each provider implementation class must:
  * Be public.
  * Be a subtype of the service type, **or** provide a `public static` no-argument method named `provider()` returning a type assignable to the service.
  * Have a public no-argument constructor if it is used directly as a subtype provider.
  * Be in the declaring provider module (the implementation class cannot come from another module).
* A provider implementation package does **not** have to be exported; `ServiceLoader` can instantiate it because the provider module declares `provides`.
* A provider implementation must have an accessible no-argument constructor; a provider with only `Impl2(String)` fails compilation:
  `the service implementation does not have a default constructor`.
* A non-public provider class fails compilation:
  `... is not public in ...`.
* A class that is neither a subtype nor has a valid `provider()` factory fails compilation:
  `the service implementation type must be a subtype of the service interface type, or have a public static no-args method named "provider"...`.
* `uses`/`provides` are covered in detail in the services notes; remember that a modular consumer missing `uses` fails at runtime when `ServiceLoader.load` is called (`ServiceConfigurationError: ... does not declare 'uses'`).

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `module com.example.app { }` | **Compiles** | Empty strong module; still reads `java.base`. |
| `module com.example.app { requires java.base; }` | **Compiles** | Redundant explicit `java.base` require. |
| `module a { requires b; } module b { requires a; }` | **Compiler Error** | Cyclic dependence. |
| `module m { requires same; requires same; }` | **Compiler Error** | `duplicate requires: same`. |
| `module m { requires missing.lib; }` with no missing.lib available | **Compiler Error** | `module not found: missing.lib`. |
| `module m { requires static opt.lib; }` without opt.lib at compile time | **Compiler Error** | Optional runtime dependency still must be observable at compile time. |
| `module m { exports missing.pkg; }` | **Compiler Error** | `package is empty or does not exist: missing.pkg`. |
| `module m { exports p; exports p; }` | **Compiler Error** | `duplicate or conflicting exports: p`. |
| `module m { exports p to consumer; }` | **Compiles** | Qualified export to a named module. |
| `module m { opens missing.pkg; }` | **Compiles with warning** | `package is empty or does not exist`; no compile-time access granted. |
| `open module m { opens p; }` | **Compiler Error** | `'opens' only allowed in strong modules`. |
| `open module m { exports p; uses spi.Service; }` | **Compiles** | Open module may have exports, requires, uses, and provides. |
| `module consumer { uses spi.Service; }` without reading/importing service module | **Compiler Error** | Service package/type is not visible without a readable dependency. |
| `provides spi.Service with p.NonPublic;` | **Compiler Error** | Provider class must be public. |
| `provides spi.Service with p.ImplWithArgCtor;` | **Compiler Error** | Provider type lacks a public no-arg constructor. |
| `provides spi.Service with p.NotAService;` | **Compiler Error** | Not a subtype and no valid public static no-arg `provider()` method. |
| `provides spi.Service with p.Factory;` where Factory has `public static Service provider()` | **Compiles** | Provider method form is valid. |
| Provider implementation in a non-exported package, declared with `provides` | **Valid at runtime** | `ServiceLoader` can instantiate provider without exporting its package. |
| Consumer with no `uses` calls `ServiceLoader.load(Service.class)` | **Runtime Error** | `ServiceConfigurationError: ... does not declare 'uses'`. |
| Deep reflection into a non-opened package from another module | **Runtime Error** | `InaccessibleObjectException` unless `opens`/open module/`--add-opens` is used. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Complete Strong Module Declaration
```java
module com.example.app {
    requires java.logging;
    requires transitive com.example.api;
    requires static com.example.optional;

    exports com.example.app;
    exports com.example.internalapi to com.example.framework;

    opens com.example.model;
    opens com.example.diagnostics to com.example.framework;

    uses com.example.spi.Service;
    provides com.example.spi.Service with com.example.impl.ServiceImpl;
}
// Compiles when all required/optional modules are observable at compile time,
// all exported/opened packages exist, and the service declarations are valid.
```

### B. Invalid Module Directives
```java
/*
module bad.exports {
    exports no.such.package;
}
// DOES NOT COMPILE: package is empty or does not exist: no.such.package

module bad.duplicate {
    requires java.logging;
    requires java.logging;
}
// DOES NOT COMPILE: duplicate requires: java.logging

module bad.cycle.a { requires bad.cycle.b; }
module bad.cycle.b { requires bad.cycle.a; }
// DOES NOT COMPILE: cyclic dependence involving bad.cycle.a

module bad.open {
    opens some.pkg;
}
// DOES NOT COMPILE if declared as: open module bad.open { opens some.pkg; }
// 'opens' only allowed in strong modules
*/
```

### C. Open Module versus `opens` Directive
```java
/*
open module com.example.openapp {
    requires java.sql;
    exports com.example.openapp.api;
    // All packages are open for deep reflection at runtime.
    // Only com.example.openapp.api is exported for ordinary compilation.
}

module com.example.strongapp {
    requires java.sql;
    exports com.example.strongapp.api;
    opens com.example.strongapp.model to com.example.framework;
    // Only model is open, and only to com.example.framework.
}
*/
```

### D. Provider Declaration Forms
```java
/*
module com.example.provider {
    requires com.example.spi;

    // 1. Direct subtype with public no-arg constructor:
    provides com.example.spi.Service with com.example.provider.DirectImpl;

    // 2. Multiple implementations:
    provides com.example.spi.OtherService with
        com.example.provider.FirstImpl,
        com.example.provider.SecondImpl;

    // 3. Class with public static no-arg provider() factory method:
    provides com.example.spi.FactoryService with com.example.provider.Factory;
}

com.example.provider/com/example/provider/Factory.java:
package com.example.provider;

public class Factory {
    public static com.example.spi.FactoryService provider() {
        return new com.example.spi.FactoryService() {
            public String name() { return "factory"; }
        };
    }
}
*/
// ServiceLoader.load(FactoryService.class) can instantiate the result of
// Factory.provider().
```

### E. Reflection Needs `opens`, Not Just `exports`
```java
/*
module com.example.model {
    exports com.example.model;
    // opens com.example.model;  // uncomment to permit deep reflection
}

// In another module:
Field field = MyClass.class.getDeclaredField("secret");
field.setAccessible(true);
*/
// Without opens/open module/--add-opens:
// InaccessibleObjectException: Unable to make field ... accessible:
// module com.example.model does not "opens com.example.model" to ...
```

### F. Valid Module Declaration Runtime Confirmation
```java
/*
module com.example.declared {
    exports com.example.declared;
}

package com.example.declared;

public class Main {
    public static void main(String[] args) {
        System.out.println("declared");
    }
}
*/
// javac -d out --module-source-path src --module com.example.declared
// java --module-path out -m com.example.declared/com.example.declared.Main
// Output:
// declared
```
