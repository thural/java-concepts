# Coding Functional Interfaces (OCP Java SE 21 | 1Z0-830)

**Chapter 8: Lambdas and Functional Interfaces** | Scope: Functional interface definition, `@FunctionalInterface`, abstract vs. default/static/private methods, and Object-method rules.

---

## 1. Core Concepts & Exam Rules

### A. Definition of a Functional Interface
* An interface with **exactly one abstract method** (after accounting for inherited methods) is a **functional interface**.
* **`@FunctionalInterface` annotation:**
  * Optional, but compiler checks the rule when present.
  * Applying it to an interface with zero or more than one abstract method → **Compiler Error**.
* **Methods that do not count as the single abstract method:**
  * `default` methods (count = 0).
  * `static` methods.
  * `private` methods (Java 9+).
  * `public` methods inherited from `Object` when redeclared in the interface—such as `equals(Object)`, `hashCode()`, `toString()`—are not counted as abstract methods for functional-interface purposes.
* An interface may extend another interface:
  * If it inherits one abstract method and adds none, it can still be functional.
  * If it adds another distinct abstract method, it becomes non-functional.
  * Redeclaring the same abstract method does not create a second one.
* **Generic functional interfaces:** Type parameters are allowed, e.g., `interface Transformer<T, R> { R transform(T input); }`.

### B. Using Lambdas with Functional Interfaces
* Assignment, method argument, return type, and cast provide the target type.
* The lambda's parameter count/types and return type must match the single abstract method.
* A lambda cannot implement multiple abstract methods; only one abstract method is permitted.
* **Checked exceptions:** If the functional interface method declares checked exceptions, the lambda body may throw them; if it does not, checked exceptions must be caught inside the lambda.

### C. Common Examples
```java
@FunctionalInterface
interface Calculator { int calculate(int a, int b); }

@FunctionalInterface
interface Validator { boolean validate(String s); default void log() {} static void info() {} }
```
* `Calculator` and `Validator` are functional; `Validator` has one abstract method `validate`, while `log`/`info` do not count.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Interface with one abstract method + default/static methods | **Functional** | Only the abstract method counts. |
| Interface with two abstract methods annotated `@FunctionalInterface` | **Compiler Error** | More than one abstract method. |
| Interface with zero abstract methods annotated `@FunctionalInterface` | **Compiler Error** | Must contain exactly one abstract method. |
| Empty interface not annotated | **Valid interface, not functional** | Cannot be a lambda target. |
| Interface with one abstract method + redeclared `Object.equals(Object)` | **Functional** | `Object` methods do not count as abstract methods for this rule. |
| Interface with `boolean equals(String s)` (not `Object` signature) | **Adds abstract method** | Not an `Object` method signature; can make interface non-functional. |
| Subinterface redeclares parent's abstract method with same signature | **Functional** | Same abstract method, not a second one. |
| Subinterface adds a second abstract method | **Not functional** | Two distinct abstract methods. |
| `Calculator calc = (a, b) -> a + b;` | **Valid** | Matches `int calculate(int, int)`. |
| `Calculator calc = (a, b) -> a + b;` then `calc.calculate(2, 3);` | **Valid output:** `5` | Lambda executes. |
| `Calculator calc = (a) -> a + 1;` | **Compiler Error** | Wrong parameter count for `calculate(int, int)`. |
| Lambda method body throws checked `Exception` when interface method does not declare `throws` | **Compiler Error** | Checked exception must be handled or declared. |
| `@FunctionalInterface` on a class | **Compiler Error** | Annotation target is interface only. |
| Interface method with default implementation + no abstract method annotated `@FunctionalInterface` | **Compiler Error** | Zero abstract methods. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
@FunctionalInterface
interface Formatter<T> {
    String format(T value);
    default String formatTwice(T value) {
        return format(value) + format(value);
    }
    static boolean isNonNull(Object o) {
        return o != null;
    }
}

public class FunctionalInterfaceDemo {
    public static void main(String[] args) {
        Formatter<Integer> formatter = value -> "[" + value + "]";
        System.out.println(formatter.format(7));          // [7]
        System.out.println(formatter.formatTwice(7));     // [7][7]
        System.out.println(Formatter.isNonNull("x"));     // true
    }
}
```

### B. Functional Inheritance
```java
interface Transformer<T, R> {
    R transform(T input);
}

@FunctionalInterface
interface StringToInt extends Transformer<String, Integer> {
    // inherits the single abstract method transform(String) -> Integer
}

public class FunctionalInheritanceDemo {
    public static void main(String[] args) {
        StringToInt length = s -> s.length();
        System.out.println(length.transform("OCP21")); // 5
    }
}
```

### C. Edge Cases and Compiler Traps
```java
public class FunctionalInterfaceTraps {
    // DOES NOT COMPILE: two abstract methods
    // @FunctionalInterface
    // interface TwoMethods { void a(); void b(); }

    // DOES NOT COMPILE: zero abstract methods
    // @FunctionalInterface
    // interface NoAbstract { default void a() {} }

    // Valid: equals(Object) does not count as another abstract method
    @FunctionalInterface
    interface WithObjectMethod {
        void run();
        boolean equals(Object other);
    }

    // DOES NOT COMPILE: two abstract methods because equals(String) is not Object signature
    // @FunctionalInterface
    // interface BadEquals {
    //     void run();
    //     boolean equals(String other);
    // }

    public static void main(String[] args) {
        WithObjectMethod w = () -> System.out.println("ran");
        w.run();
    }
}
```
