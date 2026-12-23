# Primitives, References & Wrappers (OCP Java SE 21 | 1Z0-830)

## 1. Core Concepts & Exam Rules

### A. Primitives vs. Reference Types
Java divides all data into two categories: **primitive types** and **reference types**.

| Feature | Primitive Types | Reference Types |
| :--- | :--- | :--- |
| **Memory storage** | Stores actual value directly in the memory allocated for the variable | Stores a memory address (pointer) referring to an object on the heap |
| **Naming convention** | Lowercase (e.g., `int`, `double`, `boolean`) | Starts with uppercase letter (e.g., `String`, `Integer`) |
| **Objects & GC** | Not objects; never garbage collected | Reference points to an unnamed heap object; the **object** is garbage collected, not the reference |
| **Calling methods** | **No** — calling a method triggers a **compiler error** | **Yes** — assuming reference is not `null` (otherwise `NullPointerException` at runtime) |
| **Assigning `null`** | **No** — triggers a **compiler error** | **Yes** — indicates reference does not point to any object |
| **Default value (instance/class fields)** | `0` for numeric primitives, `false` for `boolean` | `null` |
| **Default value (local variables)** | **None** (must be initialized before use) | **None** (must be initialized before use) |

* **Access rule:** An object sits on the heap with no name, so it can be accessed only through a reference variable.

---

### B. Numeric Wrapper Classes & Primitive Extraction
* **Purpose:** Each primitive type has a corresponding **wrapper class** acting as a reference type (e.g., `Integer` for `int`). Use a wrapper class when an object representation is required (such as allowing a `null` value).
* **Inheritance hierarchy:** Numeric wrapper classes inherit from `java.lang.Number` and `java.lang.Object`.
* **Shared heap object:** A single `Integer` object on the heap can be referenced simultaneously by an `Integer`, a `Number`, or an `Object` reference.
* **`instanceof` behavior:** Evaluating `instanceof` with `Integer`, `Number`, or `Object` on any of those references returns `true` because the underlying heap object is an `Integer`.
* **Conversions & extraction:**
  * Convert between a `String` and a numeric primitive or wrapper object (producing e.g. an `int` primitive or an `Integer` reference object).
  * Numeric wrapper classes extending `Number` provide primitive extraction methods such as `intValue()` and `doubleValue()` to retrieve the underlying primitive value.

---

### C. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason |
| :--- | :--- | :--- |
| `int value = null;` | **Compiler Error** | Primitives cannot be assigned `null`. |
| `Integer count = null;` | **Valid** | Wrapper classes are reference types and can hold `null`. |
| `int len = greeting.length();` (`greeting` is `String`) | **Valid** | `String` is a reference type and supports method calls. |
| `int bad = len.length();` (`len` is `int`) | **Compiler Error** | Primitives do not have methods. |
| `Integer zooTime = Integer.valueOf(9); Number num = zooTime; Object obj = zooTime;` | **Valid** | Creates **1** `Integer` object on the heap with **3** references pointing to it. |
| Calling a method on a `null` reference (e.g., `count.intValue()` when `count == null`) | **Runtime Exception** | Throws `NullPointerException`. |
| `num instanceof Integer` (where `num` points to `Integer` object) | **Valid output:** `true` | `instanceof` checks the underlying object type on the heap. |
| Reading an uninitialized instance/class field | **Valid output:** `0` / `false` / `null` | Fields receive default values based on type. |
| Reading an uninitialized local variable | **Compiler Error** | Local variables do not receive default values. |

---

## 2. Code Snippets & Edge-Case Examples

### Core Working Syntax: References, Wrappers & Multiple Pointers
```java
public class PrimitivesReferencesWrappers {
    // Instance fields receive default values: 0, false, null
    int defaultInt;
    boolean defaultBoolean;
    String defaultString;
    Integer defaultWrapper;

    public static void main(String[] args) {
        String greeting = "hello";
        int greetingLength = greeting.length();

        Integer count = null;
        Integer zooTime = Integer.valueOf(9);
        Number numberRef = zooTime;
        Object objectRef = zooTime;

        // Only 1 Integer object exists on the heap; all 3 references point to it
        System.out.println(zooTime instanceof Integer);   // true
        System.out.println(numberRef instanceof Number);  // true
        System.out.println(objectRef instanceof Object);  // true

        // Extracting primitive values from a numeric wrapper
        int primitiveInt = zooTime.intValue();
        double primitiveDouble = zooTime.doubleValue();

        PrimitivesReferencesWrappers defaults = new PrimitivesReferencesWrappers();
        System.out.println(defaults.defaultInt);      // 0
        System.out.println(defaults.defaultBoolean);  // false
        System.out.println(defaults.defaultString);   // null
        System.out.println(defaults.defaultWrapper);  // null
    }
}
```

### Edge Cases & Compiler/Runtime Traps
```java
public class PrimitivesWrappersTraps {
    public static void main(String[] args) {
        // int value = null; // DOES NOT COMPILE: incompatible types (<null> cannot be converted to int)

        String greeting = "hello";
        int len = greeting.length();
        // int bad = len.length(); // DOES NOT COMPILE: int cannot be dereferenced (primitives have no methods)

        int uninitializedLocal;
        // System.out.println(uninitializedLocal); // DOES NOT COMPILE: variable uninitializedLocal might not have been initialized

        Integer nullableCount = null;
        // Compiles, but throws NullPointerException at runtime because reference is null
        int crash = nullableCount.intValue();
    }
}
```