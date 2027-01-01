# Passing Data among Methods (OCP Java SE 21 | 1Z0-830)

**Chapter 5: Methods** | Scope: Pass-by-value semantics, primitive vs. reference arguments, reassignment vs. mutation, and return behavior.

---

## 1. Core Concepts & Exam Rules

### A. Java Is Pass-by-Value
* Java **always passes arguments by value**—a copy of the argument is passed into the parameter.
* **Primitive arguments:** Copy of the primitive value; reassigning the parameter does not affect the caller's variable.
* **Reference arguments:** Copy of the reference (address); both caller variable and parameter initially point to the same object.
  * **Mutating the object** through the parameter affects the caller's object.
  * **Reassigning the parameter** to a new object does not change the caller's reference.
* **No pass-by-reference:** `swap(a, b)` cannot swap the caller's primitive variables or references by reassigning parameters.
* **Arrays and collections are reference objects:** Passing an array/list passes a copy of the reference; element/element mutation is visible to the caller, reassigning the array parameter is not.

### B. Returning Data
* A method can return at most one value (or a reference to an object/array containing multiple values).
* Returning a reference returns a copy of the reference; caller and method may share the object.
* **`void` methods** return nothing; use `return;` to exit early.
* Java is not pass-by-result: modifying a parameter's value alone does not propagate back.

### C. String and Wrapper Immutability
* Passing a `String` or wrapper (`Integer`, etc.) passes a reference copy, but because the objects are immutable, apparent "changes" require reassignment/new objects and do not affect the caller.
* Example: In `modify(String s) { s += "!"; }`, `s` is reassigned to a new `String`; caller's original `String` is unchanged.
* **Wrapper caching** can affect `==` for small `Integer` values, but not pass-by-value rules.

### D. Common Exam Traps
* **Reassignment vs. mutation:** `list.add("x")` mutates; `list = new ArrayList<>()` reassigns the local copy only.
* **Array element assignment** is visible through the shared array reference.
* **Reference reassignment inside method** does not change caller's reference.
* **Method return ignored:** Calling a method that returns a new immutable object without assigning the result discards the change.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `void change(int x) { x = 99; }` called with `int a = 1;` | **Valid output:** `a` remains `1` | Primitive parameter copy is reassigned locally. |
| `void change(StringBuilder sb) { sb.append("!"); }` | **Caller's builder mutated** | Parameter copies the reference; same object mutated. |
| `void change(StringBuilder sb) { sb = new StringBuilder("new"); }` | **Caller's builder unchanged** | Parameter reference reassigned locally only. |
| `void change(int[] arr) { arr[0] = 42; }` | **Caller's `arr[0]` becomes `42`** | Shared array object mutated through copied reference. |
| `void change(int[] arr) { arr = new int[]{9}; }` | **Caller's array unchanged** | Local reference reassigned only. |
| `void swap(int a, int b) { int t = a; a = b; b = t; }` | **Caller's values unchanged** | Java is pass-by-value; cannot swap caller variables. |
| `void upper(String s) { s = s.toUpperCase(); }` | **Caller's String unchanged** | Immutable/new reference assigned only to local parameter. |
| `void returnCheck() { return 1; }` | **Compiler Error** | Void method cannot return a value. |
| `int getValue() { }` | **Compiler Error** | Non-void method must return on all paths. |
| Passing `null` to a method that dereferences parameter | **Runtime Exception** | `NullPointerException` if method invokes member on null. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Primitive vs. Object Reference
```java
public class PassingDataDemo {
    static void changePrimitive(int n) {
        n = 100; // only local copy changes
    }

    static void mutateBuilder(StringBuilder sb) {
        sb.append(" World"); // mutates shared object
    }

    static void reassignBuilder(StringBuilder sb) {
        sb = new StringBuilder("Replaced"); // only local reference changes
    }

    public static void main(String[] args) {
        int value = 5;
        changePrimitive(value);
        System.out.println(value); // 5

        StringBuilder text = new StringBuilder("Hello");
        mutateBuilder(text);
        System.out.println(text); // Hello World

        reassignBuilder(text);
        System.out.println(text); // Hello World
    }
}
```

### B. Array Mutation vs. Reassignment
```java
import java.util.Arrays;

public class ArrayPassingDemo {
    static void mutate(int[] data) {
        data[0] = 99;
    }

    static void reassign(int[] data) {
        data = new int[] {1, 2, 3};
    }

    public static void main(String[] args) {
        int[] numbers = {10, 20};
        mutate(numbers);
        System.out.println(Arrays.toString(numbers)); // [99, 20]

        reassign(numbers);
        System.out.println(Arrays.toString(numbers)); // [99, 20]
    }
}
```

### C. Edge Cases: Immutability and Attempted Swap
```java
public class PassByValueTraps {
    static void trySwap(StringBuilder a, StringBuilder b) {
        StringBuilder temp = a;
        a = b;
        b = temp; // only local parameter references are swapped
    }

    static void modifyString(String s) {
        s = s.concat("!"); // creates new String, reassigns local parameter
    }

    public static void main(String[] args) {
        StringBuilder x = new StringBuilder("X");
        StringBuilder y = new StringBuilder("Y");
        trySwap(x, y);
        System.out.println(x + " " + y); // X Y

        String word = "Java";
        modifyString(word);
        System.out.println(word); // Java
    }
}
```
