# Local & Instance Variables and Modifiers (OCP Java SE 21 | 1Z0-830)

**Chapter 5: Methods** | Scope: Local variable and parameter modifiers, instance variable declarations/defaults, and declaration traps.

---

## 1. Core Concepts & Exam Rules

### A. Allowed Modifiers on Local Variables & Parameters
* **`final` is the only modifier permitted** on a local variable or method parameter.
* Applying access modifiers (`public`, `private`, `protected`), `static`, or `abstract` to a local variable or method parameter causes a **compiler error**.
* Local variables never receive default values (unlike instance and `static` fields).

| Modifier Applied to Local Variable / Parameter | Result |
| :--- | :--- |
| `final` | **Valid** |
| `public` / `private` / `protected` | **Compiler Error** |
| `static` | **Compiler Error** |
| `abstract` | **Compiler Error** |

---

### B. `final` Local Variables & Method Parameters
* **Single assignment:** A `final` local variable does **not** need to be initialized on the same line it is declared, but it can be assigned a value **at most once**. Attempting to reassign it causes a **compiler error**.
* **`final` parameters:** Already initialized by the caller when the method is invoked. Any attempt to reassign a `final` parameter inside the method body causes a **compiler error**.
* **Unused variables:** Declaring a `final` local variable without ever initializing it **compiles** cleanly as long as you never read it.
* **Reference immutability trap:** Marking a reference variable `final` only locks the **reference** so it cannot be reassigned to point to a different object. It does **not** prevent mutating the object's internal state (e.g., `sb.append(...)`, `list.add(...)`, or modifying an array element).

| Action on `final` Local Variable / Parameter | Primitive | Reference Type |
| :--- | :--- | :--- |
| Initialize on declaration line | **Valid** | **Valid** |
| Defer initialization to a later line (before read) | **Valid** | **Valid** |
| Reassign variable to a new value / object | **Compiler Error** | **Compiler Error** |
| Reassign a `final` method parameter inside method body | **Compiler Error** | **Compiler Error** |
| Mutate object state via `final` reference (e.g., `sb.append("x")`) | N/A | **Valid** |
| Declare `final` local variable, never initialize, never read | **Valid** | **Valid** |
| Declare `final` local variable, never initialize, then read | **Compiler Error** | **Compiler Error** |

---

### C. Definite Assignment & Conditional Branches
* **Must be initialized before reading:** Just like non-`final` local variables, a `final` local variable must be definitely assigned on every reachable path before it is read.
* **Mutually exclusive branches (`if`/`else`):** The compiler tracks control flow across `if`/`else` paths. Assigning a `final` variable once inside `if` and once inside `else` **compiles** because exactly one branch executes at runtime.
* **Missing branch (`if` without `else`):** Initializing a `final` variable only inside an `if` block and reading it afterward fails to compile (`variable might not have been initialized`).
* **Double assignment on the same path:** Assigning a `final` variable inside a branch and also assigning it unconditionally afterward (or before) fails to compile (`variable might already have been assigned`).

---

### D. Declaring Instance Variables
* **Location:** Declared directly inside a class body, outside methods/constructors/initializer blocks.
* **`var` is not allowed for fields:** `private var count = 1;` → **Compiler Error**. `var` works only for local variables (and lambda parameters in some contexts).
* **Allowed modifiers on instance fields:** access modifiers (`public`, `private`, `protected`, package-private), `static`, `final`, `transient`, `volatile`.
* **Default values:** Instance fields receive type defaults (`0`/`0.0`, `false`, `null`) before constructors and initializers run; local variables do not.
* **Instance vs. static fields:** Instance fields belong to each object; static fields belong to the class and are shared by all instances.
* **`final` instance fields:** Must be assigned exactly once by declaration, instance initializer, or every non-delegating constructor path.
* **`this` qualification:** Use `this.field` to distinguish an instance field from a parameter/local with the same name; unqualified `field` refers to the local/parameter when one shadows it.
* **Shadowing:** A local variable or parameter may reuse a field name; the field remains accessible through `this`.
* **Multiple declaration rule:** `int a = 1, b = 2;` allowed for variables of the same type; `int a = 1, String b = "x";` is a compiler error.

| Declaration | Valid? | Reason |
| :--- | :--- | :--- |
| `private int count;` in class body | **Valid** | Instance field with default `0`. |
| `final String name;` in class body | **Valid if assigned once** | Blank final field must be initialized by each constructor path/initializer. |
| `private var count = 1;` in class body | **Compiler Error** | `var` not allowed on fields. |
| `static int total;` in class body | **Valid** | Static field shared by class; default `0`. |
| `public static final int LIMIT = 10;` in class body | **Valid** | Constant field. |

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `final int x = 10;` | **Valid** | Legal `final` modifier and single assignment. |
| `final int x; x = 10; System.out.println(x);` | **Valid Output:** `10` | Deferred single assignment before read. |
| `final int unused;` (never initialized, never read) | **Valid** | Compiler requires assignment only if read. |
| `final StringBuilder sb = new StringBuilder("Hello"); sb.append(" Java");` | **Valid Output:** `Hello Java` | Mutates object state; reference itself is unchanged. |
| `final int hours; if (flag) hours = 8; else hours = 4; System.out.println(hours);` | **Valid Output:** `8` or `4` | Assigned once on every mutually exclusive path. |
| `private int x = 1;` / `static int x = 1;` inside a method | **Compiler Error** | Only `final` is allowed on local variables. |
| `final int x = 1; x = 2;` | **Compiler Error** | Cannot reassign a `final` local variable. |
| `void run(final int n) { n = 5; }` | **Compiler Error** | `final` parameter is already initialized by caller. |
| `final StringBuilder sb = new StringBuilder("A"); sb = new StringBuilder("B");` | **Compiler Error** | Cannot reassign a `final` reference variable. |
| `final int x; if (flag) x = 1; System.out.println(x);` | **Compiler Error** | `variable x might not have been initialized`. |
| `final int x; if (flag) x = 1; x = 2;` | **Compiler Error** | `variable x might already have been assigned`. |
| `final String text = null; System.out.println(text.length());` | **Runtime Exception** | Compiles cleanly; throws `NullPointerException`. |
| `class C { int count; boolean active; String name; }` and reading all after `new C()` | **Valid Output:** `0 false null` | Instance fields receive default values. |
| `private var count = 1;` in class body | **Compiler Error** | `var` cannot be used for fields. |
| `class C { void m() { int x; System.out.println(x); } }` | **Compiler Error** | Local variables have no default values. |
| `class C { int x; C(int x) { this.x = x; } }` | **Valid** | `this.x` disambiguates field from parameter. |
| `class C { final int x; C() { } }` | **Compiler Error** | Blank final instance field not initialized on constructor path. |
| `class C { int a = 1, String b = "x"; }` | **Compiler Error** | Multiple declarations must share one type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

```java
public class LocalVariablesAndModifiersValid {

    public void demonstrateDeferredAssignment() {
        final int answer;
        answer = 42; // Valid: single assignment before read
        System.out.println(answer);
    }

    public void demonstrateUnusedFinal() {
        final int neverUsed; // Valid: never read
    }

    public void demonstrateFinalReferenceMutation() {
        final StringBuilder greeting = new StringBuilder("Hello");
        greeting.append(" Java"); // Valid: mutates object state, not the reference
        System.out.println(greeting);
    }

    public void demonstrateFinalParameter(final int limit, final StringBuilder buffer) {
        buffer.append(limit); // Valid: mutates referenced object
        System.out.println(buffer);
    }

    public void demonstrateMutuallyExclusiveBranches(boolean isWeekend) {
        final int hours;
        if (isWeekend) {
            hours = 8;
        } else {
            hours = 4;
        }
        System.out.println(hours);
    }

    public static void main(String[] args) {
        LocalVariablesAndModifiersValid demo = new LocalVariablesAndModifiersValid();
        demo.demonstrateDeferredAssignment();
        demo.demonstrateUnusedFinal();
        demo.demonstrateFinalReferenceMutation();
        demo.demonstrateFinalParameter(21, new StringBuilder("Java "));
        demo.demonstrateMutuallyExclusiveBranches(true);
    }
}
```

### B. Edge Cases & Compiler/Runtime Traps

```java
public class LocalVariablesAndModifiersTraps {

    public void invalidModifiers() {
        // public int count = 1;    // DOES NOT COMPILE: 'public' not allowed on local variables
        // private int count = 1;   // DOES NOT COMPILE: 'private' not allowed on local variables
        // protected int count = 1; // DOES NOT COMPILE: 'protected' not allowed on local variables
        // static int count = 1;    // DOES NOT COMPILE: 'static' not allowed on local variables
        // abstract int count = 1;  // DOES NOT COMPILE: 'abstract' not allowed on local variables
    }

    public void reassignmentTraps(final int score) {
        final int base = 10;
        // base = 20; // DOES NOT COMPILE: cannot assign a value to final variable base

        // score = 100; // DOES NOT COMPILE: final parameter score may not be assigned

        final StringBuilder label = new StringBuilder("Hello");
        label.append(" World"); // Valid
        // label = new StringBuilder("Other"); // DOES NOT COMPILE: cannot reassign final reference
    }

    public void branchAssignmentTraps(boolean flag) {
        final int uninitializedBranch;
        if (flag) {
            uninitializedBranch = 5;
        }
        // System.out.println(uninitializedBranch); // DOES NOT COMPILE: variable might not have been initialized

        final int doubleAssigned;
        if (flag) {
            doubleAssigned = 1;
        }
        // doubleAssigned = 2; // DOES NOT COMPILE: variable might already have been assigned
    }

    public void runtimeNullTrap() {
        final String missing = null;
        System.out.println(missing.length()); // Compiles; throws NullPointerException at runtime
    }
}
```