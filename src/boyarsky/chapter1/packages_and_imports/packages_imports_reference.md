# Packages & Imports (`packages_and_imports.md`)

**OCP Java SE 21 Developer (1Z0-830)** | Chapter 1: *Building Blocks*

---

## 1. Core Concepts & Exam Rules

### A. Source File Element Ordering
Both `package` and `import` statements are optional. When present, they must appear in this strict order:
1. `package` declaration (first non-comment statement in the file)
2. `import` statement(s)
3. Class / type declaration

* Placing `import` before `package` or placing a class declaration before `package` or `import` causes a **compiler error**.
* Extra whitespace and comments do not affect element order.

### B. Package Declarations & Folder Alignment
* A **package** logically groups classes and maps directly to a directory hierarchy on disk.
* Dots (`.`) translate to directory separators (e.g., `package pond.shore;` maps to `pond/shore`).
* **Same-package visibility:** Classes inside the same package do not need to import each other to reference one another by simple name.

### C. Automatic `java.lang` Imports & Missing Imports
* Java implicitly imports every class in `java.lang` (e.g., `String`, `System`, `Object`) into every source file.
* Writing `import java.lang.*;` or `import java.lang.String;` is redundant but **compiles cleanly** without error.
* Importing a class from the same package is also redundant and **compiles cleanly**.
* Referencing a class outside `java.lang` and the current package without an `import` (or fully qualified name) causes a **compiler error** (`error: cannot find symbol`).

### D. Wildcard Import Rules (`*`)
An `import` statement tells the compiler where to locate referenced types.

| Rule | Behavior | Exam Impact |
| :--- | :--- | :--- |
| **One level only** | `import pond.*;` matches **only** direct classes in `pond` | Does **not** import subpackages (e.g., `pond.swan`, `pond.shore`) or their classes |
| **Types only** | Standard `import pkg.*;` imports class/type names only | Never imports static fields or methods |
| **No runtime overhead** | Used strictly at compile time to resolve names | Does not slow execution or bloat compiled `.class` files |
| **Redundant imports** | `import java.lang.*;` or importing from the same package | Valid; compiles without error |
| **Naming collisions** | Two wildcard imports containing the same class name (e.g., `java.util.Date` and `java.sql.Date`) | **Compiler error** if referenced without an explicit import or fully qualified name |

### E. Resolving Naming Collisions
* **Explicit import precedence:** When a wildcard import and an explicit class import both match a class name, the **explicit class import wins** and the code compiles.
* **Fully qualified class name (FQCN):** Specifying the full package path (e.g., `java.sql.Date`) avoids ambiguity when using both classes in the same file.

### F. Static Imports (Comparison & Syntax Traps)
* Regular `import` imports **classes/types**.
* `import static` imports **static members** (methods or variables) only.

| Syntax | Outcome | Reason |
| :--- | :--- | :--- |
| `import static java.util.Arrays.asList;` | **Valid** | Imports the static method `asList` (call as `asList(...)`) |
| `import static java.util.Arrays.*;` | **Valid** | Imports all static members of `Arrays` |
| `import static java.util.Arrays;` | **Compiler Error** | Cannot use `import static` to import a class |
| `static import java.util.Arrays.*;` | **Compiler Error** | Reversed keyword order (`import static`, not `static import`) |
| Calling `Arrays.asList("one")` after only `import static java.util.Arrays.asList;` | **Compiler Error** | `Arrays` class itself was not imported |

---

## 2. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason |
| :--- | :--- | :--- |
| `package pond.shore;` using `String` and `System` with no imports | **Valid** | `java.lang` is automatically imported |
| `import java.lang.*;` or importing a class from the same package | **Valid** | Redundant imports compile without error |
| `import pond.*;` referencing `Swan` in `pond.swan` | **Compiler Error** | Wildcards match one level only; subpackages are not imported |
| `import pond.shore.*;` referencing `Bird` in `pond.shore` | **Valid** | Wildcard imports all direct classes in `pond.shore` |
| `import java.util.*;` + `import java.sql.*;` + referencing `Date` | **Compiler Error** | Ambiguous reference (`java.util.Date` vs. `java.sql.Date`) |
| `import java.util.*;` + `import java.sql.Date;` + referencing `Date` | **Valid** | Explicit import takes precedence over wildcard import |
| Placing `import` before `package`, or `class` before `package`/`import` | **Compiler Error** | Violates strict `package` -> `import` -> `class` order |
| Using `Random` without importing `java.util.Random` or `java.util.*` | **Compiler Error** | `error: cannot find symbol` |
| `import static java.util.Arrays;` | **Compiler Error** | Static imports apply only to static members, not classes |
| `static import java.util.Arrays.*;` | **Compiler Error** | Invalid keyword order; must be `import static` |

---

## 3. Code Snippets & Edge-Case Examples

### Core Working Syntax

#### 1. File Ordering, Folder Mapping, and Automatic `java.lang` Import
```java
// File location: pond/shore/Bird.java
package pond.shore;

public class Bird {
    public String status = "floating";

    public void printStatus() {
        System.out.println(status); // String and System come from java.lang
    }
}
```

#### 2. Explicit Imports, Redundant Imports, and Same-Package Access
```java
// File location: structure/Meerkat.java
package structure;

import java.lang.*;         // Redundant, but compiles cleanly
import structure.Meerkat;   // Redundant same-package import, compiles cleanly
import java.util.*;         // Imports direct classes in java.util

public class Meerkat {
    double weight;

    public double getWeight() {
        return weight;
    }

    double height;
}
```

#### 3. Resolving Collisions with Explicit Import Precedence
```java
import java.util.*;
import java.sql.Date; // Takes precedence over java.util.* for Date

public class DateSelection {
    Date sqlDate;
    java.util.Date utilDate; // FQCN required to also use the other Date
}
```

---

### Edge Cases & Compiler Traps

#### 1. Wildcard One-Level-Only Trap
```java
// Assumes pond.shore.Bird and pond.swan.Swan exist
package pond.duck;

import pond.*;        // Imports classes directly in pond only (NOT subpackages)
import pond.shore.*;  // Imports Bird

public class Duckling {
    Bird bird = new Bird();
    // Swan swan = new Swan(); // DOES NOT COMPILE: cannot find symbol (pond.swan not imported)
}
```

#### 2. Missing Import & Ambiguous Wildcard Trap
```java
import java.util.*;
import java.sql.*;

public class ImportTraps {
    public static void main(String[] args) {
        // Date ambiguousDate; // DOES NOT COMPILE: reference to Date is ambiguous
    }
}
```

```java
public class MissingImportTrap {
    public static void main(String[] args) {
        // Random random = new Random(); // DOES NOT COMPILE: cannot find symbol (missing import java.util.Random)
    }
}
```

#### 3. Element Ordering Traps
```java
import java.util.*;
// package invalid.order; // DOES NOT COMPILE: package must be first non-comment statement

public class WrongOrder {}
```

#### 4. Static Import Traps
```java
// import static java.util.Arrays;        // DOES NOT COMPILE: static import is only for static members
import static java.util.Arrays.asList;
// static import java.util.Arrays.*;      // DOES NOT COMPILE: must be 'import static'

public class BadZooParking {
    public static void main(String[] args) {
        asList("one");
        // Arrays.asList("one");          // DOES NOT COMPILE: Arrays class is not imported
    }
}
```