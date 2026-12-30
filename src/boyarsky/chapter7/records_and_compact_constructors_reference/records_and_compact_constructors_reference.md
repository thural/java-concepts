# Records and Compact Constructors (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Declaration, Immutability & Compiler-Generated Members
* **Declaration:** `public record Name(Type1 field1, Type2 field2) { }`
  * Records with **zero fields** (`public record Empty() { }`) are valid.
  * Every header component is implicitly `private final`.
  * Records are implicitly `final` (cannot be marked `abstract` or extended).
  * Immutability: no setter methods are generated; to "change" a value, instantiate a new record copying the preserved fields.
* **Automatically generated members** (unless explicitly overridden/redeclared):
  * **Canonical (long) constructor:** parameters match the exact order and types in the record header. Calling with a different order or missing arguments fails to compile.
  * **Accessor methods:** named directly after each field (e.g., `numberEggs()`, `name()`), with **no** `get` or `is` prefix.
  * **`equals()`:** returns `true` if each corresponding field is equal via `equals()`.
  * **`hashCode()`:** consistent hash computed from all declared fields.
  * **`toString()`:** formatted string showing record name and field values (e.g., `Crane[numberEggs=0, name=Craig]`).
  * **No-arg constructor:** generated **only** when the record declares zero fields.

### B. Record Constructors (Compact, Long & Overloaded)

| Constructor Type | Syntax | Field Assignment Rule | Key Exam Trap |
| :--- | :--- | :--- | :--- |
| **Compact** | `public Name { ... }` | Implicitly calls long constructor at the end using (possibly modified) parameters | **No parentheses `()`**; **cannot** read or assign `this.field` |
| **Long (Canonical)** | `public Name(Type1 f1, Type2 f2) { ... }` | Must explicitly assign **every** `final` field using `this.` | Missing any `this.field = ...` fails to compile |
| **Overloaded** | `public Name(OtherType x) { this(...); }` | Must delegate to another constructor via `this(...)` as the **first statement** | Cannot assign `this.field`; **no recursive cycles** |

* **Compact constructor parameter transformation:** reassigning a parameter (e.g., `name = name.trim();` or `if (level == null) level = Level.DEFAULT;`) modifies the **input parameter**, not the instance field. Java automatically assigns the transformed parameters to the `final` fields when the compact constructor completes.
* **Static factory methods:** records may declare `static` factory methods (e.g., `parse(String[] args)`) to construct instances cleanly, though callers can still bypass them via `new Record(...)` unless invariants are also enforced in a compact constructor.

### C. Record Restrictions & Allowed Customizations

| Feature | Allowed? | Rule / Exam Trap |
| :--- | :---: | :--- |
| Instance fields outside header | **No** | Compiler error, even if `private final` |
| Instance initializer blocks `{ ... }` | **No** | Compiler error; initialize in constructors only |
| Extending a class or another record | **No** | Implicitly `final` |
| Marking record `abstract` | **No** | Implicitly `final` |
| Static fields (mutable or `final`) | **Yes** | Static fields do **not** have to be `final` |
| Static methods & static initializers | **Yes** | Allowed just like regular classes |
| Implementing interfaces | **Yes** | Regular or `sealed` interfaces |
| Overriding generated methods | **Yes** | Accessors, `equals()`, `hashCode()`, `toString()` |
| Nested types (classes, interfaces, enums, records) | **Yes** | Nested records are **implicitly `static`** (cannot access enclosing outer instance variables) |

### D. Pattern Matching & `switch` Rules with Records (Java 21)
* **Record patterns in `instanceof` and `switch`:** deconstruct a record's components directly into local pattern variables (e.g., `case Point(int x, int y) -> ...`).
* **Type inference with `var`:** any component type in a record pattern may be replaced with `var` (e.g., `Pair(var a, var b)`), and the compiler infers the exact component type declared in the record header.
* **Nested record patterns:** records containing other records can be expanded inline; every pattern variable name in the same pattern must be **unique** (reusing a name causes a compiler error).
* **Generic record patterns:** follow generic compatibility rules (e.g., `List`, `List<?>`, `List<? extends Object>`, `ArrayList<String>` are valid where declared type allows); diamond syntax `List<>` fails to compile.
* **`switch` dominance & `when` guards:**
  * Specific `case` branches with `when` guards must appear before broader unguarded `case` branches.
  * Placing an unguarded `case Type x ->` before another `case Type y when ... ->` causes a **compiler error (dominance / unreachable code)**.
* **`switch` exhaustiveness:**
  * Pattern-matching `switch` **statements and expressions** must be exhaustive.
  * A `default` branch is **optional** if all possible types of the record or target type are covered (e.g., an unguarded record pattern matching the exact switch variable type).
* **`null` handling in `switch`:** without an explicit `case null ->` branch (placed before `default`), passing `null` compiles cleanly and throws a **`NullPointerException` at runtime**.

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `public Record() { ... }` compact constructor | **Compiler Error** | Compact constructors cannot have parentheses `()` |
| `this.field = value;` inside compact constructor | **Compiler Error** | Cannot read or assign `this.` fields in a compact constructor |
| Missing `this.field = field;` in long constructor | **Compiler Error** | All `final` record fields must be initialized |
| Overloaded constructor omitting `this(...)` on line 1 | **Compiler Error** | Must delegate to another constructor as first statement |
| Recursive `this(...)` constructor cycle | **Compiler Error** | Recursive constructor invocation |
| Declaring instance field outside record header | **Compiler Error** | Records cannot declare extra instance fields |
| Declaring instance initializer `{ ... }` in record | **Compiler Error** | Instance initializers disallowed in records |
| Marking record `abstract` or using `extends` | **Compiler Error** | Records are implicitly `final` |
| Duplicate pattern variable names in nested record pattern | **Compiler Error** | Local pattern variable names must be distinct |
| Unguarded pattern dominating subsequent `case` | **Compiler Error** | Case label is dominated by a preceding case label |
| Nested `record` inside class without `static` keyword | **Valid Output** | Nested records are implicitly `static` |
| Non-`final` `static` field inside record | **Valid Output** | Static fields in records do not need to be `final` |
| Passing `null` into `switch` without `case null` | **Runtime Exception** | Throws `NullPointerException` at runtime |
| Throwing `IllegalArgumentException` in compact constructor | **Runtime Exception** | Valid guard clause behavior |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

```java
public record Crane(int numberEggs, String name) {
    private static int count = 0;

    public Crane {
        if (numberEggs < 0) {
            throw new IllegalArgumentException("Eggs cannot be negative");
        }
        name = name == null ? "UNKNOWN" : name.trim().toUpperCase();
        count++;
    }

    public Crane(String name) {
        this(0, name);
    }

    public static int getCount() {
        return count;
    }
}
```

```java
public record Pair<T, U>(T first, U second) { }

public class RecordPatternDemo {
    static void describe(Object obj) {
        switch (obj) {
            case null -> System.out.println("Null value");
            case Pair(String s, var second) when s.isEmpty() ->
                System.out.println("Empty key, value=" + second);
            case Pair(var first, var second) ->
                System.out.println(first + " -> " + second);
            default -> System.out.println("Other: " + obj);
        }
    }
}
```

```java
public class Outer {
    String instanceName = "Outer";

    record NestedRecord(String label) {
        private static int shared = 0;

        void print() {
            System.out.println(label + ":" + shared);
        }
    }
}
```

### B. Edge Cases & Compiler/Runtime Traps

```java
public record InvalidRecordTraps(String title, int seconds) {
    // private final String genre = "Rock"; // DOES NOT COMPILE: extra instance field not allowed
    // { seconds = 0; }                     // DOES NOT COMPILE: instance initializer not allowed

    // public InvalidRecordTraps() { }      // DOES NOT COMPILE: compact constructor cannot have ()

    public InvalidRecordTraps {
        if (seconds < 0) {
            seconds = 0;                    // Valid: modifies input parameter
        }
        // this.title = title.trim();       // DOES NOT COMPILE: cannot use this. in compact constructor
    }

    public InvalidRecordTraps(String title) {
        // if (title == null) title = "";   // DOES NOT COMPILE: this(...) must be first statement
        this(title, 0);
    }
}
```

```java
// public abstract record BadAbstract(int id) { }      // DOES NOT COMPILE: implicitly final
// public record BadSub(int id) extends Object { }     // DOES NOT COMPILE: cannot use extends

record Bear(String name) { }
record Couple(Bear a, Bear b) { }

public class PatternTraps {
    static void check(Object obj) {
        // DOES NOT COMPILE: duplicate pattern variable name 'name'
        // if (obj instanceof Couple(Bear(String name), Bear(String name))) { }

        switch (obj) {
            case Couple(Bear(var first), Bear(var second)) ->
                System.out.println(first + " & " + second);
            // case Couple(Bear(var a), Bear(var b)) when a.isEmpty() -> { } // DOES NOT COMPILE: dominated by preceding case
            default -> System.out.println("Other");
        }
    }
}
```