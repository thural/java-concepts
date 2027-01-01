# Designing Methods (OCP Java SE 21 | 1Z0-830)

**Chapter 5: Methods** | Scope: Method declaration syntax, return types, parameters, modifiers, method body rules, and declaration traps.

---

## 1. Core Concepts & Exam Rules

### A. Method Declaration Anatomy
```java
accessModifier optionalSpecifiers returnType methodName(parameterList) throwsList {
    methodBody
}
```
* **Access modifiers:** `public`, `protected`, package-private (omitted), `private`.
* **Optional specifiers:** `static`, `final`, `abstract`, `synchronized`, `native`, `strictfp`.
* **Return type:** Any primitive, reference type, or `void`. If not `void`, every reachable path must return a compatible value.
* **Method name:** Valid Java identifier (not a keyword); may be same as a constructor-like name only if it has a return type.
* **Parameter list:** May be empty; parameters need type and name; `final` allowed on parameters; varargs allowed as the last parameter only.
* **`throws` clause:** Optional comma-separated list of exception types (checked exceptions must be declared or handled at call sites).
* **Method body:** Required for concrete methods; absent for `abstract` methods.

### B. Method Return Rules
* **`void` methods:** Cannot return a value; `return;` is allowed to exit early; no `return expr;`.
* **Value-returning methods:** Must return a value of a compatible type on every path; `return` exits immediately.
* **Missing return path:** `if (flag) return 1;` without a return on the other path → **Compiler Error** (`missing return statement`).
* **Unreachable code:** Statements after an unconditional `return`/`throw` → **Compiler Error**.
* **Returning from `void`:** `return value;` → **Compiler Error**.
* **Method overloading is allowed:** Same name, different parameter list (see `overloading_methods`).

### C. Modifiers and Context Restrictions
* **`abstract` methods:** Cannot have a body; only in abstract classes (or interfaces, where `public abstract` is implicit); cannot be `private`, `static`, or `final` in an abstract class.
* **`static` methods:** Belong to the class, cannot access instance members directly, cannot be overridden (can be hidden), no `this`/`super`.
* **`final` methods:** Cannot be overridden by subclasses; `final` + `abstract` is a compiler error.
* **`private` methods:** Only accessible within the declaring class; not inherited.
* **`native` methods:** No body, implemented in platform-dependent code; cannot be combined with `abstract`.
* **`synchronized` methods:** Acquire the object's monitor (`this` for instance/`Class` for static); only on concrete methods.

### D. Parameter Rules
* **Pass-by-value:** Java always passes arguments by value (see `passing_data_among_methods`).
* **Parameter shadowing:** A parameter may shadow a field; use `this.field` to access the field.
* **Unnamed/uninitialized parameters:** Parameters are always initialized by the caller; reassigning a parameter is allowed unless `final`.
* **Varargs:** `Type... name` must be last; internally an array; only one varargs parameter.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `public int sum(int a, int b) { return a + b; }` | **Valid** | Proper declaration and return. |
| `public void log() { return; }` | **Valid** | Early return from void method. |
| `public void log() { return 5; }` | **Compiler Error** | Void method cannot return a value. |
| `public int calc(boolean flag) { if (flag) return 1; }` | **Compiler Error** | Missing return on false path. |
| `public int calc() { return 1; System.out.println(); }` | **Compiler Error** | Unreachable statement after return. |
| `public static void m() { System.out.println(this); }` | **Compiler Error** | `this` unavailable in static context. |
| `public abstract final void m();` | **Compiler Error** | Conflict: abstract method cannot be final. |
| `public abstract void m() { }` | **Compiler Error** | Abstract method cannot have a body. |
| Method declared `void` called where a value is expected (`int x = log();`) | **Compiler Error** | `void` produces no value. |
| `public void m(final int x) { x = 2; }` | **Compiler Error** | Cannot reassign final parameter. |
| `public void m(int... nums) { }` | **Valid** | Legal varargs declaration. |
| `public void m(int... a, int b)` | **Compiler Error** | Varargs must be the last parameter. |
| `public void m(int a) { int a = 2; }` | **Compiler Error** | Duplicate parameter/local name in same scope. |
| `public int get() { return "text"; }` | **Compiler Error** | Incompatible return type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
public class MethodDesignDemo {
    private int count;

    public int increment(int amount) {
        count += amount;
        return count;
    }

    protected void log(String message) {
        if (message == null) {
            return; // valid early exit from void method
        }
        System.out.println(message);
    }

    public final String status() {
        return "count=" + count;
    }

    public static void main(String[] args) {
        MethodDesignDemo demo = new MethodDesignDemo();
        demo.increment(3);
        demo.log("ready");
        System.out.println(demo.status()); // count=3
    }
}
```

### B. Static vs. Instance and `this`
```java
public class MethodContextDemo {
    private int value = 5;

    public void setValue(int value) {
        this.value = value; // disambiguate parameter from field
    }

    public static int doubleIt(int n) {
        return n * 2; // no instance state needed
    }

    public static void main(String[] args) {
        MethodContextDemo demo = new MethodContextDemo();
        demo.setValue(9);
        System.out.println(demo.value); // 9
        System.out.println(doubleIt(4)); // 8
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public abstract class MethodTrapExamples {
    // DOES NOT COMPILE: abstract method with body
    // public abstract void invalid() { }

    // DOES NOT COMPILE: abstract + final conflict
    // public abstract final void invalid2();

    // DOES NOT COMPILE: missing return path
    // public int invalid3(boolean flag) { if (flag) return 1; }

    // DOES NOT COMPILE: return value from void method
    // public void invalid4() { return 1; }

    public void validVoid() {
        return;
    }

    public int validReturn(boolean flag) {
        if (flag) {
            return 1;
        }
        return 0;
    }
}
```
