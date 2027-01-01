# Overloading Methods (OCP Java SE 21 | 1Z0-830)

**Chapter 5: Methods** | Scope: Method overloading rules, signature matching, overload resolution, ambiguity traps, and constructor comparisons.

---

## 1. Core Concepts & Exam Rules

### A. What Makes a Valid Overload
* **Overloading:** Multiple methods in the same class (or inherited methods) with the **same name** but **different parameter lists**.
* **Parameter list differences that count:**
  * Different number of parameters.
  * Different parameter types.
  * Different order of parameter types (when types differ).
* **Not part of the signature (cannot distinguish overloads):**
  * Return type.
  * Access modifier (`public`, `private`, etc.).
  * `static` vs. instance status.
  * `final` on parameters.
  * Parameter names.
  * `throws` clause.
  * Generic type parameter names (after erasure may conflict).
* **Varargs overloads:** `m(int...)` can coexist with `m(int)` / `m(int, int)`; fixed-arity methods are preferred over varargs at resolution.

### B. Overload Resolution Rules (Simplified)
When multiple overloads match, Java chooses the **most specific applicable** method:
1. Exact match wins.
2. Widening primitive conversion preferred over boxing/unboxing in applicable phases.
3. Boxing/unboxing considered when no exact/widening match.
4. Varargs considered last.
5. If two candidates are equally specific/ambiguous → **Compiler Error** (`reference to ... is ambiguous`).
* **`null` argument:** Can match any reference-type parameter; if multiple unrelated reference overloads exist, call is ambiguous (`m(String)` vs. `m(Integer)` with `m(null)`).
* **`null` with primitive parameter:** Not applicable (null cannot convert to primitive); `m(Object)` may be selected if available.
* **Primitive widening vs. boxing:** `m(long)` is preferred over `m(Integer)` for an `int` argument in many cases; `m(Integer)` is not applicable to `int` without boxing and reference widening/boxing interactions can be tricky.

### C. Method Overloading vs. Overriding
* **Overloading:** Compile-time selection based on reference type and argument types (static polymorphism).
* **Overriding:** Runtime selection based on object type for inherited instance methods with the same signature.
* **Return-type covariance** applies to overriding, not overloading; two methods differing only by return type in the same class are duplicate declarations → compiler error.
* **Constructor overloading:** Separate constructors in same class with different parameter lists (see Chapter 6 notes).
* **Overloads can be in superclass/subclass:** Subclass may overload inherited methods with different parameter lists; same signature + different return type is override/invalid rules.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `void m(int x)` and `void m(int x, int y)` | **Valid overloads** | Different parameter count. |
| `void m(int x)` and `void m(long x)` | **Valid overloads** | Different parameter types. |
| `void m(int x)` and `void m(String x)` | **Valid overloads** | Different parameter types. |
| `void m(int x)` and `int m(int x)` | **Compiler Error** | Return type alone cannot distinguish overloads. |
| `void m(int x)` and `static void m(int x)` | **Compiler Error** | Same signature; static/instance conflict. |
| `void m(int x)` and `void m(final int x)` | **Compiler Error** | `final` on parameter does not change signature. |
| `void m(int x)` and `void m(int y)` | **Compiler Error** | Parameter names do not change signature. |
| `m(null)` with overloads `m(String)` and `m(Integer)` | **Compiler Error** | Ambiguous; neither reference type is more specific. |
| `m(null)` with overloads `m(String)` and `m(Object)` | **Valid — calls `m(String)`** | `String` is more specific than `Object`. |
| `m(5)` with overloads `m(long)` and `m(Integer)` | **Valid — calls `m(long)`** | Widening preferred over boxing in matching phase. |
| `m(5)` with overloads `m(long)` and `m(double)` | **Valid — calls `m(long)`** | `int`→`long` is more specific/narrower widening than `double`. |
| `m(5)` with overloads `m(Long)` and `m(Integer)` | **Valid — calls `m(Integer)`** | Boxing `int`→`Integer` is allowed; `int`→`long`→`Long` requires widening plus boxing and is not applicable. |
| `m(int...)` called with no args | **Valid** | Varargs creates empty array. |
| `m(int)` and `m(int...)` called with one int | **Valid — calls `m(int)`** | Fixed-arity preferred over varargs. |
| `m(int, int)` and `m(int...)` called with `(1, 2)` | **Valid — calls `m(int, int)`** | Fixed-arity more specific. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Valid Overloads
```java
public class OverloadDemo {
    static void print(int value) {
        System.out.println("int: " + value);
    }

    static void print(String value) {
        System.out.println("String: " + value);
    }

    static void print(int a, int b) {
        System.out.println("two ints: " + a + "," + b);
    }

    public static void main(String[] args) {
        print(7);          // int: 7
        print("seven");    // String: seven
        print(1, 2);       // two ints: 1,2
    }
}
```

### B. Overload Resolution with Widening, Boxing, and Null
```java
public class ResolutionDemo {
    static void choose(long value) { System.out.println("long"); }
    static void choose(Integer value) { System.out.println("Integer"); }

    static void pick(String s) { System.out.println("String"); }
    static void pick(Object o) { System.out.println("Object"); }

    public static void main(String[] args) {
        choose(5);      // long (widening preferred over boxing)
        choose(5L);     // long (exact)
        pick(null);     // String (more specific reference type)
    }
}
```

### C. Edge Cases & Compiler Traps
```java
public class OverloadTraps {
    // DOES NOT COMPILE: duplicate signature (return type ignored)
    // int get() { return 1; }
    // String get() { return "x"; }

    // DOES NOT COMPILE: static vs instance same signature
    // static void run() {}
    // void run() {}

    // DOES NOT COMPILE: final parameter does not distinguish
    // void send(int x) {}
    // void send(final int x) {}

    static void ambiguous(String s) {}
    static void ambiguous(Integer i) {}
    // ambiguous(null); // DOES NOT COMPILE: ambiguous

    static void varargs(int... nums) { System.out.println("varargs"); }
    static void varargs(int n) { System.out.println("single"); }

    static void call() {
        varargs(1); // calls single (fixed arity preferred)
        varargs(1, 2); // calls varargs
    }

    public static void main(String[] args) {
        call();
    }
}
```
