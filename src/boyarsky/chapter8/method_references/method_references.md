# Using Method References (OCP Java SE 21 | 1Z0-830)

**Chapter 8: Lambdas and Functional Interfaces** | Scope: Four method-reference forms, target typing, constructor references, and overload/ambiguity traps.

---

## 1. Core Concepts & Exam Rules

### A. Method Reference Forms
| Form | Syntax | Matches Functional Interface Method | Example |
| :--- | :--- | :--- | :--- |
| **Static method** | `ClassName::staticMethod` | Signature matches static method parameters/return | `Integer::parseInt` |
| **Bound instance method** | `instance::instanceMethod` | Parameters match method parameters; receiver is captured instance | `str::length` |
| **Unbound instance method** | `ClassName::instanceMethod` | First parameter is receiver (`ClassName`), remaining are method args | `String::length` |
| **Constructor reference** | `ClassName::new` | Parameters match a constructor overload; return `ClassName` | `ArrayList::new` |
| **Array constructor** | `Type[]::new` | `int` length → new array | `String[]::new` |

* Method references are shorthand for lambdas: `x -> obj.method(x)` becomes `obj::method`.
* Target type is still a **functional interface**; the method reference is compatible only if the referenced method's signature matches the interface's single abstract method.
* **Static vs. unbound instance distinction:**
  * `String::length` matches `Function<String, Integer>` (`String` arg becomes receiver).
  * `str::length` (bound) matches `Supplier<Integer>` (`length()` takes no args).
* **Constructor reference** can match interfaces supplying constructor arguments, e.g., `Function<String, StringBuilder>` with `StringBuilder::new`.
* **No method references for:** invoking a method that doesn't exist, non-static access from static context without receiver, private inaccessible methods, or mismatched return types.

### B. Rules and Compatibility
* Overloaded method names can make a method reference **ambiguous** if the target functional interface signature matches more than one overload or can't disambiguate.
* Generic method references infer type parameters from the target type.
* **`super::method`** and **`this::method`** are valid method reference forms.
* **`Class::instanceMethod` requires an unbound receiver parameter**: `String::toUpperCase` works as `Function<String, String>`, not as `Supplier<String>` without an instance.
* A method reference can reference a method returning `void` only when the functional interface method returns `void` (e.g., `System.out::println` as `Consumer<String>`).

---

### C. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Function<String, Integer> f = Integer::parseInt;` | **Valid** | Static method `parseInt(String) -> int` boxes to `Integer`. |
| `Function<String, Integer> f = String::length;` | **Valid** | Unbound instance method: first arg `String` becomes receiver. |
| `Supplier<Integer> s = String::length;` | **Compiler Error** | Unbound instance method requires a `String` receiver parameter; `Supplier.get()` takes none. |
| `String text = "OCP"; Supplier<Integer> s = text::length;` | **Valid** | Bound instance method captures `text`. |
| `Supplier<String> s = StringBuilder::new;` | **Valid** | No-arg constructor reference. |
| `Function<String, StringBuilder> f = StringBuilder::new;` | **Valid** | Constructor accepting `String`. |
| `IntFunction<String[]> factory = String[]::new;` | **Valid** | Array constructor reference; takes length. |
| `Consumer<String> c = System.out::println;` | **Valid** | Return `void` matches `Consumer.accept`. |
| `Function<String, String> f = String::trim;` | **Valid** | Returns new `String`. |
| `Function<String, String> f = text::toUpperCase;` | **Valid** | Bound instance method. |
| `Supplier<String> s = String::toUpperCase;` | **Compiler Error** | Unbound method needs a `String` receiver argument. |
| `Function<String, Integer> f = Integer::valueOf;` | **Valid** | Overloads exist (`valueOf(int)`, `valueOf(String)`); the `String` target signature selects `valueOf(String)`. |
| Method reference to inaccessible `private` method of another class | **Compiler Error** | Method not accessible. |
| `Function<String, Integer> f = s -> s.length();` replaced by `String::length` | **Valid** | Equivalent lambda shorthand. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: All Four Forms
```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.BiFunction;
import java.util.function.Function;
import java.util.function.Supplier;

public class MethodReferenceDemo {
    public static void main(String[] args) {
        // 1. Static method reference
        Function<String, Integer> parse = Integer::parseInt;
        System.out.println(parse.apply("42")); // 42

        // 2. Bound instance method reference
        String text = "OCP";
        Supplier<Integer> length = text::length;
        System.out.println(length.get()); // 3

        // 3. Unbound instance method reference
        Function<String, Integer> stringLength = String::length;
        System.out.println(stringLength.apply("Java")); // 4

        // 4. Constructor reference
        Supplier<List<String>> listFactory = ArrayList::new;
        List<String> list = listFactory.get();
        list.add("ok");
        System.out.println(list); // [ok]
    }
}
```

### B. Boundary Cases: `this`, `super`, and Overloads
```java
import java.util.function.Function;

public class AdvancedMethodRefDemo {
    static String staticUpper(String s) {
        return s.toUpperCase();
    }

    public static void main(String[] args) {
        Function<String, String> ref = AdvancedMethodRefDemo::staticUpper;
        System.out.println(ref.apply("java")); // JAVA

        Function<String, Integer> valueOf = Integer::valueOf; // String overload selected
        System.out.println(valueOf.apply("123")); // 123

        Function<String, String> upper = String::toUpperCase;
        System.out.println(upper.apply("ocp")); // OCP
    }
}
```

### C. Edge Cases and Compiler Traps
```java
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Supplier;

public class MethodReferenceTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: unbound instance method requires receiver argument
        // Supplier<Integer> bad = String::length;

        // DOES NOT COMPILE: wrong target signature (takes no args)
        // Function<String, String> bad2 = System.out::println; // println returns void

        // Valid replacement:
        Consumer<String> printer = System.out::println;
        printer.accept("printed");

        Function<String, Integer> ok = String::hashCode;
        System.out.println(ok.apply("x")); // hash code of "x"
    }
}
```
