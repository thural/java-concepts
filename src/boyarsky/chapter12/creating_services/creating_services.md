# Creating Services (OCP Java SE 21 | 1Z0-830)

**Chapter 12: Modules** | Scope: service modules, provider modules, consumer modules, `uses`/`provides`, `ServiceLoader`, provider implementation rules, and service runtime errors.

---

## 1. Core Concepts & Exam Rules

### A. Service Architecture
* A **service** is a well-known interface or abstract class that decouples a consumer from implementations.
* A **service provider** is a module (or classpath JAR) that supplies one or more implementations.
* A **consumer** looks up providers through `java.util.ServiceLoader`.
* Typical module roles:
  1. **Service module:** defines and exports the service interface/class.
  2. **Provider module:** `requires` the service module and declares `provides ... with ...`.
  3. **Consumer module:** `requires` the service module, declares `uses ...`, and calls `ServiceLoader.load(...)`.
* One module can play multiple roles (for example, define a service and provide an implementation, or consume one service and provide another).
* The service type must be accessible to both providers and consumers; normally its package is exported by the service module.

### B. Service Module
```java
module com.example.spi {
    exports com.example.spi;
}
```
```java
package com.example.spi;

public interface Greeter {
    String greet(String name);
}
```
* The service type is usually a public interface, though an abstract class is also possible.
* The service module does not need `uses` or `provides` just to define a service.
* Export the package containing the service type (or at least export it to provider/consumer modules with qualified exports).

### C. Provider Module
```java
module com.example.provider {
    requires com.example.spi;
    provides com.example.spi.Greeter with com.example.provider.EnglishGreeter;
}
```
```java
package com.example.provider;

public class EnglishGreeter implements com.example.spi.Greeter {
    public EnglishGreeter() { }

    public String greet(String name) {
        return "Hello, " + name;
    }
}
```
* Provider implementation rules for `provides Service with Impl`:
  * The provider class must be **public**.
  * It must either:
    * implement/extend the service type and have a **public no-argument constructor**, or
    * have a `public static` no-argument method named `provider()` that returns a type assignable to the service.
  * The provider class must belong to the provider module.
  * The provider's package does **not** need to be exported; `ServiceLoader` can load it through the module's `provides` declaration.
* Multiple implementation classes can be listed:
  ```java
  provides com.example.spi.Greeter with
      com.example.provider.EnglishGreeter,
      com.example.provider.FrenchGreeter;
  ```
* Multiple `provides` directives in one module are allowed.
* If the provider class is non-public, the module declaration fails to compile:
  `... is not public in ...`.
* If the provider subtype lacks a public no-arg constructor, compilation fails:
  `the service implementation does not have a default constructor: ...`.
* If a class is not a subtype and has no valid `provider()` method, compilation fails:
  `the service implementation type must be a subtype of the service interface type, or have a public static no-args method named "provider" returning the service implementation`.
* A provider method can return an anonymous or private/internal implementation; the class declaring `provider()` must still be public and located in the provider module.

### D. Consumer Module
```java
module com.example.consumer {
    requires com.example.spi;
    uses com.example.spi.Greeter;
}
```
```java
package com.example.consumer;

import com.example.spi.Greeter;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        for (Greeter greeter : ServiceLoader.load(Greeter.class)) {
            System.out.println(greeter.greet("Ada"));
        }
    }
}
```
* A modular consumer **must declare `uses`** for the service it loads with `ServiceLoader`.
* Missing `uses` is not a compile error when compiling the code; at runtime, `ServiceLoader.load` fails with:
  `java.util.ServiceConfigurationError: com.example.spi.Greeter: module ... does not declare 'uses'`.
* `ServiceLoader.load(Greeter.class)` returns a `ServiceLoader<Greeter>`; it is `Iterable`, so enhanced for loops work.
* `ServiceLoader` API highlights:
  * `iterator()` — lazily instantiates providers; order is unspecified.
  * `stream()` — returns provider entries/providers; supports filtering/mapping/count.
  * `findFirst()` — returns `Optional<T>` for the first provider if any; empty when no provider is available.
  * `reload()` — clears the provider cache.
  * `load(Class<T>)` uses the current thread context class loader; overloads can supply a specific `ClassLoader`.
* If no provider modules are available, `ServiceLoader.load` succeeds but yields no providers; this is **not** an error, and `findFirst()` returns `Optional.empty()`.
* Iteration/instantiation is lazy: provider constructors are called when a provider is retrieved, not necessarily when `ServiceLoader.load` is called.
* Provider discovery order is not guaranteed; do not depend on the order of `ServiceLoader` iteration or `findFirst()` when multiple providers are present.
* Only `provides` implementations declared by observable provider modules (or `META-INF/services` configurations for non-modular providers) are discovered.
* Provider modules do not need to be directly `requires`-ed by the consumer; when services are used in a modular application, provider modules on the module path can be bound as service providers. They must be present/observable.

### E. Non-Modular Provider Configuration
* For a plain classpath JAR, service providers are listed in:
  ```text
  META-INF/services/com.example.spi.Greeter
  ```
  The file contains one fully qualified implementation class name per line (comments start with `#`).
* On the classpath there is no `module-info.java`; `ServiceLoader` uses `META-INF/services` files. A modular consumer `uses` declaration still applies to modular service loading; classpath/unnamed-module consumers are not required to declare `uses`.
* When migrating, a non-modular provider JAR placed on the module path as an automatic module may still rely on its `META-INF/services` configuration; however, an explicit modular provider should use `provides ... with` instead.

### F. Service Errors and Resolution
* `ServiceConfigurationError` extends `Error` (unchecked) and indicates:
  * The consumer module does not declare `uses`.
  * A provider class cannot be loaded/instantiated (missing class, no public no-arg constructor at runtime, exception thrown by constructor/factory).
  * Malformed provider configuration or invalid provider type.
* Provider module resolution:
  * Provider modules must be on the module path (or in the module layer) to be discovered.
  * If a provider module is missing from the runtime, the consumer still runs with zero providers (unless something else requires that provider).
  * If a provider class is in a module that is present but the module was not resolved, service binding normally resolves provider modules for `uses` declarations; missing provider classes for an otherwise selected provider produce `ServiceConfigurationError`.
* `ServiceLoader.Provider<T>` (from `stream()`) exposes `type()` and `get()`; providers are instantiated by `get()`.
* `ServiceLoader` is not thread-safe; avoid sharing a single loader/iterator across threads without synchronization.

---

### G. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Provider class is `public`, implements service, has public no-arg constructor, declared with `provides` | **Valid** | Provider can be loaded by `ServiceLoader`. |
| Provider class is package-private, declared with `provides` | **Compiler Error** | `... is not public in ...`. |
| Provider class has no public no-arg constructor, declared with `provides` | **Compiler Error** | `the service implementation does not have a default constructor: ...`. |
| Provider class is not a service subtype and has no valid `provider()` method | **Compiler Error** | Service implementation type must be subtype or have public static no-arg `provider()`. |
| Provider class has `public static Service provider()` | **Compiles and loads** | Factory method form of service provider. |
| Provider implementation package is not exported | **Valid** | `ServiceLoader` can instantiate declared provider without exporting its package. |
| Service interface package is not exported from service module | **Compiler Error** in consumer/provider | Package/type not visible; export the service package. |
| Consumer module imports and uses service but omits `uses`; `ServiceLoader.load(Service.class)` is executed | **Runtime Error** | `ServiceConfigurationError: ... does not declare 'uses'`. |
| Consumer declares `uses`, but no provider is on module path | **Valid output** | `ServiceLoader` yields no elements; `findFirst()` returns `Optional.empty()`. |
| Consumer declares `uses`; two provider modules on module path | **Valid output** | Both providers may be returned; iteration order is unspecified. |
| Consumer calls `findFirst()` with two providers | **Valid, but order unspecified** | Any one provider may be returned; do not rely on a particular provider. |
| Provider implementation throws in constructor | **Runtime Error** while iterating | `ServiceConfigurationError` wrapping provider instantiation failure. |
| `provides` implementation listed twice or service missing from provider module | **Compiler Error** | Duplicate/invalid declaration or type not visible without `requires` service module. |
| Classpath application loads a provider via `META-INF/services` and calls `ServiceLoader.load` | **Valid output** | Unnamed module has no `uses` declaration requirement; `META-INF/services` configuration is used. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Service Interface Module
```java
/*
src/com.example.spi/module-info.java:
module com.example.spi {
    exports com.example.spi;
}
*/
package com.example.spi;

public interface Greeter {
    String greet(String name);
}
```

### B. Provider Module
```java
/*
src/com.example.english/module-info.java:
module com.example.english {
    requires com.example.spi;
    provides com.example.spi.Greeter with com.example.english.EnglishGreeter;
}
*/
package com.example.english;

public class EnglishGreeter implements com.example.spi.Greeter {
    public EnglishGreeter() { }

    public String greet(String name) {
        return "Hello, " + name; // Hello, Ada
    }
}
```

### C. Consumer Module
```java
/*
src/com.example.consumer/module-info.java:
module com.example.consumer {
    requires com.example.spi;
    uses com.example.spi.Greeter;
}
*/
package com.example.consumer;

import com.example.spi.Greeter;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        long count = ServiceLoader.load(Greeter.class).stream().count();
        System.out.println("count=" + count); // count=1 (with one provider)

        for (Greeter greeter : ServiceLoader.load(Greeter.class)) {
            System.out.println(greeter.greet("Ada")); // Hello, Ada
        }

        String first = ServiceLoader.load(Greeter.class)
            .findFirst()
            .map(g -> g.greet("Bob"))
            .orElse("none");
        System.out.println("first=" + first); // first=Hello, Bob (single provider)
    }
}
// Compile all modules together:
// javac -d out --module-source-path src \
//     --module com.example.spi,com.example.english,com.example.consumer
// Run with the provider module on the module path:
// java --module-path out -m com.example.consumer/com.example.consumer.Main
// Output:
// count=1
// Hello, Ada
// first=Hello, Bob
```

### D. Provider Factory Method
```java
/*
module com.example.factoryprovider {
    requires com.example.spi;
    provides com.example.spi.Greeter with com.example.factoryprovider.Factory;
}
*/
package com.example.factoryprovider;

import com.example.spi.Greeter;

public class Factory {
    public static Greeter provider() {
        return new Greeter() {
            public String greet(String name) {
                return "Factory hi, " + name;
            }
        };
    }
}
// The provider class Factory is public and has a public static no-arg
// provider() method returning Greeter. The anonymous implementation itself
// does not need a public no-arg constructor.
```

### D2. Invalid Provider Declaration
```java
/*
package com.example.badprovider;

class HiddenGreeter implements com.example.spi.Greeter {
    public HiddenGreeter() { }
    public String greet(String name) { return "hidden"; }
}

module com.example.badprovider {
    requires com.example.spi;
    provides com.example.spi.Greeter with com.example.badprovider.HiddenGreeter;
    // DOES NOT COMPILE: HiddenGreeter is not public in com.example.badprovider
}
*/
```

### E. Multiple Providers and Nondeterministic Order
```java
/*
com.example.english:   provides ...Greeter with ...EnglishGreeter;
com.example.french:    provides ...Greeter with ...FrenchGreeter;
*/
// Both modules on the module path, consumer declares uses Greeter:
// count=2
// Hello, Ada
// Bonjour, Ada
// (Iteration order may be Hello/Bonjour or Bonjour/Hello; do not depend on it.)
```

### F. Missing `uses` Runtime Failure
```java
/*
src/com.example.badconsumer/module-info.java:
module com.example.badconsumer {
    requires com.example.spi;
    // uses com.example.spi.Greeter;  // deliberately omitted
}
*/
package com.example.badconsumer;

import com.example.spi.Greeter;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        ServiceLoader.load(Greeter.class).forEach(g ->
            System.out.println(g.greet("Ada")));
    }
}
// Compiles, but at runtime when ServiceLoader.load executes:
// Output:
// Exception in thread "main" java.util.ServiceConfigurationError:
//     com.example.spi.Greeter: module com.example.badconsumer does not declare `uses`
```

### G. Classpath Provider File
```text
// File: META-INF/services/com.example.spi.Greeter
com.example.legacy.LegacyGreeter
```
```java
package com.example.legacy;

public class LegacyGreeter implements com.example.spi.Greeter {
    public LegacyGreeter() { }

    public String greet(String name) {
        return "Legacy hi, " + name; // Legacy hi, Ada
    }
}
// In a non-modular JAR, ServiceLoader discovers providers through the
// META-INF/services file rather than a provides directive.
```
