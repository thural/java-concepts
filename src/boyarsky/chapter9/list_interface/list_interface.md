# Using the List Interface (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: `List` API, index operations, linked/array implementations, sublists, equality, and traps.

---

## 1. Core Concepts & Exam Rules

### A. `List` Characteristics
* An **ordered**, **indexed** `Collection`; allows duplicates and zero-based indexing.
* Preserves insertion order in `ArrayList` and `LinkedList`.
* `List` extends `Collection`; supports positional methods in addition to collection methods.
* **List equality is order-sensitive:** `[1, 2].equals([2, 1])` is `false`.

### B. Core `List` Methods
| Method | Behavior |
| :--- | :--- |
| `add(E e)` / `add(int index, E e)` | Appends / inserts at index; invalid index throws `IndexOutOfBoundsException`. |
| `get(int index)` / `set(int index, E e)` | Reads/replaces element; invalid index throws `IndexOutOfBoundsException`. |
| `remove(int index)` | Removes and returns element at index. |
| `remove(Object o)` | Removes first matching element; returns `boolean`. |
| `indexOf(Object o)` / `lastIndexOf(Object o)` | First/last index, or `-1` if absent. |
| `subList(int from, int to)` | **View** of range `[from, to)`; changes affect original list (for mutable lists). |
| `sort(Comparator<? super E> c)` | In-place sort; requires mutable list (immutable throws `UnsupportedOperationException`). |
| `replaceAll(UnaryOperator<E>)` | Replaces each element; mutable list only. |
| `of(...)` / `copyOf(...)` | Immutable list factories (Java 10+). |

* **`remove` overload trap:** With `List<Integer>`, `list.remove(1)` removes **index 1**; `list.remove(Integer.valueOf(1))` removes value `1`. With `List<String>`, `remove("a")` resolves to `remove(Object)`.
* **Autoboxing and `remove`:** `list.remove(2)` on `List<Integer>` is index-based; to remove value 2 use `remove(Integer.valueOf(2))`.

### C. Implementations
| Implementation | Backing Structure | Best For | Nulls / Performance Notes |
| :--- | :--- | :--- | :--- |
| `ArrayList` | Resizable array | Fast random access, iteration | Allows `null`; O(1) get/set, O(n) middle insert/remove; grows automatically. |
| `LinkedList` | Doubly linked nodes | Frequent front/end insertion/removal; implements `Deque` | Allows `null`; O(1) ends, O(n) indexed access. |
| `Vector` | Synchronized array (legacy) | Legacy thread-safe list | Allows `null`; methods synchronized; prefer `CopyOnWriteArrayList`/concurrency classes. |
| `Stack` | Extends `Vector` (legacy) | Legacy LIFO | Prefer `Deque`/`ArrayDeque` for stacks. |

* **Constructors:** `new ArrayList<>()`, `new ArrayList<>(capacity)`, `new ArrayList<>(collection)`, `List.copyOf(collection)` (immutable copy rejects nulls).

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `List<String> l = new ArrayList<>(); l.add(0, "a");` | **Valid output:** `[a]` | Insert at index 0 in empty list. |
| `l.get(1);` where size is 1 | **Runtime Exception** | `IndexOutOfBoundsException`. |
| `l.set(5, "x");` where size is 2 | **Runtime Exception** | `IndexOutOfBoundsException`; `set` requires existing index. |
| `l.add(5, "x");` where size is 2 | **Runtime Exception** | `IndexOutOfBoundsException`; `add` index must be `0..size`. |
| `List<Integer> l = new ArrayList<>(List.of(10, 20)); l.remove(1);` | **Valid output:** `[10]` | Removes index 1 (value 20). |
| `List<Integer> l = List.of(10, 20); l.remove(Integer.valueOf(10));` | **Runtime Exception** | Immutable list; `UnsupportedOperationException`. |
| `List<Integer> l = new ArrayList<>(List.of(1, 2)); l.remove(1);` | **Valid output:** `[1]` | `remove(int)` removes index 1 (value `2`). |
| `List<Integer> l = new ArrayList<>(List.of(1, 2)); l.remove(Integer.valueOf(1));` | **Valid output:** `[2]` | `remove(Object)` removes value 1. |
| `list.subList(0, 2).clear();` | **Valid for mutable ArrayList** | Sublist is a view; clears elements in original range. |
| `List.of("a", "b").sort(null);` | **Runtime Exception** | Immutable list; `UnsupportedOperationException`. |
| `List.of("b", "a").indexOf("z")` | **Valid output:** `-1` | Not found returns -1. |
| `new ArrayList<>(Collections.singletonList("x"))` then `add("y")` | **Valid** | Mutable copy. |
| `new LinkedList<>().get(0)` on empty list | **Runtime Exception** | `IndexOutOfBoundsException`. |
| `List<String> l = new LinkedList<>(); l.add("a"); l.addFirst("z");` | **Valid output:** `[z, a]` | Java 21 `List` extends `SequencedCollection`, so `addFirst` is available on the `List` type. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("A");
        list.add("B");
        list.add(1, "X");
        System.out.println(list);          // [A, X, B]
        System.out.println(list.get(1));   // X
        list.set(0, "Z");
        System.out.println(list);          // [Z, X, B]
        System.out.println(list.indexOf("B")); // 2
        System.out.println(list.remove(1));    // X
        System.out.println(list);          // [Z, B]
    }
}
```

### B. Sublist View and Sorting
```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ListViewDemo {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>(List.of(5, 1, 4, 2));
        nums.sort(Comparator.naturalOrder());
        System.out.println(nums); // [1, 2, 4, 5]

        List<Integer> sub = nums.subList(1, 3); // [2, 4]
        sub.set(0, 99);
        System.out.println(nums); // [1, 99, 4, 5] (backed by original)
    }
}
```

### C. Edge Cases and Traps
```java
import java.util.ArrayList;
import java.util.List;

public class ListTraps {
    public static void main(String[] args) {
        List<Integer> values = new ArrayList<>(List.of(10, 20, 30));
        values.remove(1);                    // removes index 1 -> [10, 30]
        System.out.println(values);          // [10, 30]

        values.remove(Integer.valueOf(30));  // removes value 30 -> [10]
        System.out.println(values);          // [10]

        // List.of immutable:
        List<String> fixed = List.of("a", "b");
        // fixed.add("c");                   // UnsupportedOperationException
        // fixed.set(0, "z");                // UnsupportedOperationException

        // Index bounds:
        // fixed.get(2);                     // IndexOutOfBoundsException
    }
}
```
