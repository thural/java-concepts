# Object-Oriented Fundamentals (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### Encapsulation & Immutability
* **Encapsulation**: Restricts direct access to an object's internal state by declaring instance fields `private` and exposing controlled access/updates through public methods (getters/setters or domain methods).
  * Prevents external code from placing an object into an invalid state (e.g., negative counts).
  * Allows internal field types or logic to change without breaking callers.
  * Setters/getters are **not required** for a class to be encapsulated; keeping instance variables `private` is the defining requirement.
* **Immutable Objects**: Objects whose state **cannot change after creation** (safe for concurrency and security).
  1. Mark the class `final` **or** make all constructors `private` (prevents mutable subclasses).
  2. Mark all instance variables `private` and `final`.
  3. Define **no setter methods**.
  4. Do **not** allow referenced mutable objects (e.g., `ArrayList`, arrays) to be modified—avoid returning direct references from getters; provide **defensive copies** or read-only delegate methods (`getCount()`, `getItem(int index)`).
  5. Initialize all properties in the constructor (making a defensive copy of any mutable parameters).
* **Immutability Trap**: Marking a reference field `final` only prevents **reassigning the reference**; it does **not** prevent mutating the object's contents (e.g., `list.clear()`, `list.add(...)`).

### Inheritance Basics & `java.lang.Object`
* Declared with `extends`; establishes a **parent/superclass** and **child/subclass** relationship.
* **Transitive**: If `X extends Y` and `Y extends Z`, then `X` is a subclass/descendant of both `Y` and `Z`, and a **direct** subclass only of `Y`.
* **Single inheritance**: A Java class may extend **only one direct parent class** (prevents conflicting member inheritance). Multiple *levels* of inheritance (grandparent $\to$ parent $\to$ child) are allowed.
* **Multiple interfaces**: The exception to single inheritance—a class may implement multiple interfaces.
* **`java.lang.Object`**: Every class implicitly extends `java.lang.Object` if no other `extends` clause is specified. `Object` is the only class with no parent.
* **Primitives**: Primitive types (`int`, `boolean`, etc.) do **not** inherit from `Object` (they are not classes; autoboxing wraps them into wrapper classes that do).
* **`final` classes**: Cannot be extended. Attempting `class Sub extends FinalClass` $\to$ **Compiler Error**.
* **Top-level class access modifiers**: Only `public` or package-private (default) are allowed. Declaring a top-level class `protected` or `private` $\to$ **Compiler Error**.

| Member Access Modifier | Inherited by Subclass (Same Package)? | Inherited by Subclass (Different Package)? |
| :--- | :---: | :---: |
| `public` | Yes | Yes |
| `protected` | Yes | Yes |
| package-private (default) | Yes | No |
| `private` | **No** (never inherited) | **No** (never inherited) |

### Overriding vs. Hiding vs. Overloading vs. Redeclaring
| Mechanism | Applies To | Requirement | Resolved By | Key OCP Rule / Trap |
| :--- | :--- | :--- | :--- | :--- |
| **Method Overriding** | Instance methods (non-`private`, non-`static`) | Same signature (name + parameter types) | **Runtime object type** | Replaces parent method on **all** references (except `super`). Must be at least as accessible, no new/broader checked exceptions, covariant return type. |
| **Method Overloading** | Same-named methods | **Different** parameter list | **Compile-time reference/args** | Independent methods; override rules (return type, access, exceptions) do **not** apply. |
| **Method Hiding** | `static` methods | Same signature; **both** parent & child must be `static` | **Reference type** | Must also follow all 4 overriding rules. Mixing `static` and non-`static` $\to$ **Compiler Error**. |
| **Variable Hiding** | Instance & `static` fields | Same variable name in child class | **Reference type** | Variables **cannot** be overridden. Creates **two distinct copies** in memory (parent copy + child copy). |
| **Redeclaring** | `private` parent members | Any signature or return type | Independent | Because `private` methods are **not inherited**, child class method is completely unrelated—override rules do **not** apply. |

* **`final` methods**: Cannot be overridden (instance) or hidden (`static`) in a subclass $\to$ **Compiler Error**. (A `private final` method *can* be redeclared in a subclass because it is not inherited.)
* **`super` vs. `this`**:
  * `this` accesses current or inherited members.
  * `super` accesses **inherited** parent members only (excludes members declared in the current class).
  * Calling `method()` instead of `super.method()` inside an overriding method calls itself infinitely $\to$ **`StackOverflowError`** at runtime.

### Polymorphism, Reference Types & Casting
1. **Object type** (runtime instance in memory) determines **which properties/members exist** in memory.
2. **Reference type** (compile-time variable type) determines **which members are accessible** to the compiler.
* Casting an object reference does **not** convert or alter the object in memory; it only changes the reference view.
* **Implicit cast (upcast)**: Subtype $\to$ Supertype (no cast operator required).
* **Explicit cast (downcast)**: Supertype $\to$ Subtype (cast operator required).
  * Missing explicit cast on downcast $\to$ **Compiler Error**.
  * Valid downcast syntax where actual runtime object is incompatible $\to$ **`ClassCastException`** at runtime.
  * Cast between **unrelated classes** (neither is a subtype of the other) $\to$ **Compiler Error**.
* **Interfaces & casting**: Because a subclass *might* implement an interface, the compiler allows casting between a non-`final` class and an unrelated interface (throws `ClassCastException` at runtime). If the class is marked **`final`**, the compiler knows no subclass can exist $\to$ **Compiler Error**.
* **`instanceof` operator**:
  * Safe check before downcasting to prevent `ClassCastException`.
  * `null instanceof AnyType` always evaluates to **`false`**.
  * Using `instanceof` between two **unrelated classes** $\to$ **Compiler Error**.

### Compiler Error vs. Runtime Exception vs. Valid Output Matrix
| Scenario | Outcome |
| :--- | :--- |
| Reading hidden field via parent reference (`Parent ref = new Child(); ref.field`) | **Valid output**: Parent's field value |
| Calling overridden method via parent reference (`Parent ref = new Child(); ref.method()`) | **Valid output**: Child's overridden method |
| Extending a `final` class | **Compiler Error** |
| Top-level class declared `private` or `protected` | **Compiler Error** |
| Overriding a method with more restrictive access modifier | **Compiler Error** |
| Overriding a `final` method or hiding a `final static` method | **Compiler Error** |
| Parent method is `static` and child method is non-`static` (or vice versa) | **Compiler Error** |
| Redeclaring a `private` parent method with a different return type | **Valid** (unrelated method, not an override) |
| Downcasting supertype to subtype without explicit cast operator | **Compiler Error** |
| Casting or calling `instanceof` on two unrelated classes | **Compiler Error** |
| Downcasting a parent reference holding a parent object to a child type | **Runtime Exception** (`ClassCastException`) |
| Casting a non-`final` class reference to an unrelated interface | **Compiles**; throws **`ClassCastException`** at runtime |
| Calling `myMethod()` instead of `super.myMethod()` inside an override | **Runtime Exception** (`StackOverflowError`) |

---

## 2. Code Snippets & Edge-Case Examples

### Core Working Syntax

#### Encapsulation & True Immutability (Defensive Copy)
```java
import java.util.ArrayList;
import java.util.List;

public class Counter {
    private int count = 1;

    public void add(int amount) {
        if (amount > 0) {
            count = count + amount;
        }
    }

    public int getCount() {
        return count;
    }
}

public final class ImmutableZooRecord {
    private final List<String> favoriteFoods;

    public ImmutableZooRecord(List<String> favoriteFoods) {
        if (favoriteFoods == null || favoriteFoods.isEmpty()) {
            throw new IllegalArgumentException("favoriteFoods is required");
        }
        // Defensive copy prevents caller from mutating internal state via original list
        this.favoriteFoods = new ArrayList<>(favoriteFoods);
    }

    public int getFavoriteFoodsCount() {
        return favoriteFoods.size();
    }

    public String getFavoriteFoodsItem(int index) {
        return favoriteFoods.get(index);
    }
}
```

#### Inheritance, Overriding vs. Variable Hiding, and Polymorphism
```java
class Animal {
    protected String label = "Animal";
    protected double baseWeight = 50.0;

    public double getWeight() {
        return baseWeight;
    }

    public static String category() {
        return "General Animal";
    }

    private String secretId() {
        return "A-0";
    }
}

class Lion extends Animal {
    protected String label = "Lion"; // Hides Animal.label; two copies exist

    @Override
    public double getWeight() {
        return super.getWeight() + 20.0; // Calls parent version via super
    }

    public static String category() { // Hides Animal.category()
        return "Big Cat";
    }

    private int secretId() { // Valid: parent secretId() is private (not inherited)
        return 101;
    }
}

public class ZooCheck {
    public static void main(String[] args) {
        Lion lion = new Lion();
        Animal animalRef = lion; // Implicit upcast

        System.out.println(lion.label);        // Lion (reference type: Lion)
        System.out.println(animalRef.label);   // Animal (reference type: Animal)

        System.out.println(lion.getWeight());      // 70.0 (overridden)
        System.out.println(animalRef.getWeight()); // 70.0 (polymorphic runtime object type)

        System.out.println(lion.category());      // Big Cat (hidden static: Lion ref)
        System.out.println(animalRef.category()); // General Animal (hidden static: Animal ref)

        if (animalRef instanceof Lion downcastLion) {
            System.out.println(downcastLion.label); // Lion
        }
    }
}
```

---

### Edge Cases, Compiler Errors & Runtime Traps

#### Broken Immutability (Mutable Reference Leak)
```java
import java.util.ArrayList;
import java.util.List;

public final class MutableLeakExample {
    private final List<String> foods = new ArrayList<>();

    public MutableLeakExample() {
        foods.add("Apples");
    }

    public List<String> getFoods() {
        return foods; // Trap: returns direct mutable reference
    }

    public static void main(String[] args) {
        MutableLeakExample zebra = new MutableLeakExample();
        zebra.getFoods().clear();
        zebra.getFoods().add("Cookies");
        System.out.println(zebra.getFoods()); // [Cookies] — object was mutated despite final field
    }
}
```

#### Inheritance, Overriding & `final` Compiler Traps
```java
final class Rhinoceros {}
// class Clara extends Rhinoceros {} // DOES NOT COMPILE: cannot inherit from final Rhinoceros

// protected class ClownFish {}      // DOES NOT COMPILE: modifier protected not allowed here
// private class BlueTang {}         // DOES NOT COMPILE: modifier private not allowed here

class Bird {
    public final boolean hasFeathers() { return true; }
    public static void fly() {}
    public int getWingCount() { return 2; }
}

class Penguin extends Bird {
    // public final boolean hasFeathers() { return false; } // DOES NOT COMPILE: cannot override final method
    // public void fly() {}                                 // DOES NOT COMPILE: instance method cannot override static method
    // private int getWingCount() { return 2; }             // DOES NOT COMPILE: weaker access privilege (was public)
}
```

#### Polymorphism, Casting & `instanceof` Traps
```java
class Rodent {}
class Capybara extends Rodent {}
class Fish {}
class BirdType {}
interface Canine {}
final class FinalWolf implements Canine {}
class NonFinalWolf implements Canine {}

public class CastAndInstanceofTraps {
    public static void main(String[] args) {
        Rodent rodent = new Rodent();
        // Capybara missingCast = rodent;          // DOES NOT COMPILE: incompatible types (explicit cast required)
        Capybara badCast = (Capybara) rodent;      // Compiles; throws ClassCastException at runtime

        Fish fish = new Fish();
        // BirdType bird = (BirdType) fish;        // DOES NOT COMPILE: inconvertible types (unrelated classes)
        // if (fish instanceof BirdType b) {}      // DOES NOT COMPILE: incompatible types (unrelated classes)

        NonFinalWolf wolf = new NonFinalWolf();
        // Runnable r1 = (Runnable) wolf;          // Compiles (subclass could implement Runnable); throws ClassCastException at runtime

        FinalWolf finalWolf = new FinalWolf();
        // Runnable r2 = (Runnable) finalWolf;     // DOES NOT COMPILE: final class cannot have subclass implementing Runnable

        Rodent nullRodent = null;
        System.out.println(nullRodent instanceof Capybara); // false
    }
}
```

#### Infinite Recursion Trap in Method Overriding
```java
class Marsupial {
    public double getAverageWeight() {
        return 50.0;
    }
}

class Kangaroo extends Marsupial {
    @Override
    public double getAverageWeight() {
        return getAverageWeight() + 20.0; // Missing super: causes StackOverflowError at runtime
    }
}
```