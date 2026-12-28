# Inheritance & Access Control (OCP Java SE 21 | 1Z0-830)

**Objective:** Using Object-Oriented Concepts in Java (Chapter 6: Class Design)

---

## 1. Core Concepts & Exam Rules

### A. Extending Superclasses & Single Inheritance
* **Single inheritance:** A Java class uses `extends` to inherit from **exactly one** direct superclass.
* **Multiple class inheritance:** Disallowed (`class Sub extends A, B {}` -> **Compiler Error**).
* **Implicit root:** If no `extends` clause is declared, the class automatically extends `java.lang.Object`.
* **Inherited members:** A subclass inherits all accessible fields and methods from its parent. **Constructors are never inherited.**
* **Class access modifiers:** Top-level classes may only be `public` or package-private (default). Marking a top-level class `protected` or `private` causes a **compiler error**.

---

### B. Using `super`, `super()`, and `this`
* **Accessing superclass members with `super`:**
  * Use `super.member` to explicitly reference an inherited field or method in the parent class.
  * Required when a subclass hides a parent field or overrides a parent method and needs to access the parent's version.
* **Calling parent constructors with `super(...)`:**
  * Must be the **very first statement** in a constructor body; placing it after another statement causes a **compiler error**.
  * If omitted, the compiler automatically inserts a no-arg `super()` call as the first statement.
  * **Trap:** If the parent class defines only parameterized constructors (no accessible no-arg constructor) and the subclass omits an explicit `super(...)` call -> **Compiler Error**.
* **Variable hiding vs. method overriding:**
  * Declaring a field in a subclass with the same name as a parent field **hides** the parent field; it does **not** override it.
  * Creates two distinct copies on the child instance (one for the parent class, one for the child class).
  * **Field resolution rule:** Field access is determined by the **compile-time reference type**, not the runtime object type.

| Member Access | Inside Subclass `Lion` (extending `Animal`) | Resolved To |
| :--- | :--- | :--- |
| `label` | Unqualified field name | Subclass's own field (`Lion.label`) |
| `this.label` | Qualified with `this` | Subclass's own field (`Lion.label`) |
| `super.label` | Qualified with `super` | Parent's hidden field (`Animal.label`) |
| `parentRef.label` | Variable of reference type `Animal` pointing to `new Lion()` | Parent's hidden field (`Animal.label`) |

---

### C. Inheritance Hierarchy Initialization Order (`Child extends Parent`)
Assuming neither `Parent` nor `Child` has been initialized yet, executing `new Child()` runs in **two phases**, strictly **top-down** (`Object` → `Parent` → `Child`):

| Step | Phase | Scope | What Runs | Frequency |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Static | `Parent` | `static` field initializers + `static { }` blocks (source order) | Once |
| **2** | Static | `Child` | `static` field initializers + `static { }` blocks (source order) | Once |
| **3** | Instance | `Parent` | Instance field initializers + `{ }` blocks (source order) | Every `new Child()` |
| **4** | Instance | `Parent` | Constructor body (after `super()` / `this()` resolves) | Every `new Child()` |
| **5** | Instance | `Child` | Instance field initializers + `{ }` blocks (source order) | Every `new Child()` |
| **6** | Instance | `Child` | Constructor body (after `super()` / `this()` resolves) | Every `new Child()` |

* **Subsequent `new Child()` calls:** Steps 1–2 are **skipped**; only steps 3–6 repeat.
* **Constructor chaining (`this()` / `super()`):** Every constructor begins with `this(...)` or `super(...)` (the compiler inserts `super()` if omitted). The call chain traces **upward** to the superclass before constructor bodies unwind **top-down**.
* **Ordering rule:** A superclass constructor completes before the subclass's instance fields/blocks and constructor body run; static initialization always completes before any instance initialization in the hierarchy.

---

### D. Access Modifiers Visibility Matrix
| Modifier | Same Class | Same Package | Subclass (Different Package) | World (Different Package) |
| :--- | :---: | :---: | :---: | :---: |
| `private` | Yes | No | No | No |
| package-private (default) | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes *(via inheritance or subclass reference)* | No |
| `public` | Yes | Yes | Yes | Yes |

---

### E. Cross-Package `protected` Access Rules
When a subclass resides in a **different package** from its superclass, accessing a `protected` member inherited from the superclass is allowed in **only two ways**:
1. **Through inheritance:** Directly by name (or via `this`/`super`) inside the subclass body.
2. **Through a subclass reference:** Via a variable whose **compile-time reference type** is the subclass itself (or a subclass of it).

* **Classic OCP Exam Trap:** Accessing a `protected` member through a **superclass reference type** from inside a subclass in a different package causes a **compiler error** — even if the runtime object is an instance of the subclass.
* **Non-subclass trap:** Any unrelated class in a different package cannot access `protected` members at all, even through a subclass reference.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `super.label` inside `Lion` (both `Animal` and `Lion` declare `label`) | **Valid output:** `Animal`'s value | Explicitly bypasses `Lion`'s hidden field |
| `Animal ref = new Lion(); System.out.println(ref.label);` | **Valid output:** `Animal`'s value | Field access uses compile-time reference type |
| `Swan other = new Swan(); other.floatInWater();` (different package from `Bird`) | **Valid output** | Subclass reference type allows cross-package `protected` access |
| `floatInWater();` or `super.floatInWater();` inside `Swan` | **Valid output** | Accessed directly through inheritance |
| `Bird bird = new Swan(); bird.floatInWater();` inside `Swan` (different package) | **Compiler Error** | Superclass reference type disallowed for cross-package `protected` access |
| `Bird bird = new Swan(); System.out.println(bird.text);` inside `Swan` (different package) | **Compiler Error** | Superclass reference type disallowed for cross-package `protected` field access |
| Subclass omits `super(...)` when parent has no accessible no-arg constructor | **Compiler Error** | Compiler inserts `super()`, which does not match any parent constructor |
| `super(...)` placed after another statement in a constructor | **Compiler Error** | `super(...)` must be the first statement in the constructor |
| `new Child()` with static and instance initializers in `Parent` and `Child` | **Valid Output** | Parent static → Child static → Parent instance/constructor → Child instance/constructor; static phase runs once only |
| `class Sub extends A, B {}` | **Compiler Error** | Java does not support multiple class inheritance |
| Reading a field or calling a method on a `null` reference | **Runtime Exception** | Throws `NullPointerException` |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax

#### 1. Accessing Hidden Fields with `super` and Reference Types
```java
class Animal {
    protected String label = "Animal";
}

class Lion extends Animal {
    protected String label = "Lion";

    public void check() {
        Animal parentRef = this;
        System.out.println(label);       // Lion
        System.out.println(super.label); // Animal
        System.out.println(parentRef.label); // Animal (uses reference type, not runtime object)
    }
}

public class ZooCheck {
    public static void main(String[] args) {
        new Lion().check();
    }
}
```

#### 2. Valid Cross-Package `protected` Access
```java
package pond.shore;

public class Bird {
    protected String text = "floating";

    protected void floatInWater() {
        System.out.println(text);
    }
}
```

```java
package pond.swan;

import pond.shore.Bird;

public class Swan extends Bird {
    public void swim() {
        floatInWater();                // Valid: via inheritance
        System.out.println(text);      // Valid: via inheritance
        System.out.println(super.text);// Valid: via super
    }

    public void helpOtherSwanSwim() {
        Swan other = new Swan();
        other.floatInWater();          // Valid: subclass reference type
        System.out.println(other.text);// Valid: subclass reference type
    }
}
```

#### 3. Full `Parent` → `Child` Static and Instance Execution Order
```java
class Parent {
    static {
        System.out.print("P-S1 ");
    }

    static int parentStaticField = init("P-SF ");

    {
        System.out.print("P-I1 ");
    }

    int parentInstanceField = init("P-IF ");

    Parent() {
        System.out.print("P-C ");
    }

    static int init(String label) {
        System.out.print(label);
        return 1;
    }
}

public class Child extends Parent {
    static {
        System.out.print("C-S1 ");
    }

    static int childStaticField = init("C-SF ");

    {
        System.out.print("C-I1 ");
    }

    int childInstanceField = init("C-IF ");

    Child() {
        System.out.print("C-C ");
    }

    public static void main(String[] args) {
        new Child(); // Output: P-S1 P-SF C-S1 C-SF P-I1 P-IF P-C C-I1 C-IF C-C
        System.out.print("| ");
        new Child(); // Output: P-I1 P-IF P-C C-I1 C-IF C-C (static phase skipped)
    }
}
```

---

### B. Edge Cases & Compiler/Runtime Traps

#### 1. Cross-Package `protected` Superclass Reference Trap
```java
package pond.swan;

import pond.shore.Bird;

public class SwanTraps extends Bird {
    public void invalidAccess() {
        Bird bird = new SwanTraps();
        // bird.floatInWater();           // DOES NOT COMPILE: protected access via Bird reference in pond.swan
        // System.out.println(bird.text); // DOES NOT COMPILE: protected access via Bird reference in pond.swan
    }
}
```

#### 2. Constructor & `super(...)` Placement Traps
```java
class Mammal {
    public Mammal(int age) {
        super();
    }
}

class Ape extends Mammal {
    public Ape() {
        // DOES NOT COMPILE if super(age) is omitted: Mammal has no no-arg constructor
        super(5);
    }
}

class BadConstructorOrder extends Mammal {
    public BadConstructorOrder() {
        System.out.println("Initializing");
        // super(5); // DOES NOT COMPILE: call to super must be first statement in constructor
    }
}
```