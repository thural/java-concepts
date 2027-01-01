# Using Common Collection APIs (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: Collection hierarchy, core `Collection` methods, immutability, equality contracts, and common API traps.

---

## 1. Core Concepts & Exam Rules

### A. Collection Hierarchy
```text
Iterable
 └── Collection
      ├── List
      ├── Set ── SortedSet ── NavigableSet
      └── Queue ── Deque
Map (separate hierarchy; NOT a Collection)
 ├── SortedMap ── NavigableMap
 └── ConcurrentMap
```
* `Collection` extends `Iterable`; enhanced `for` works with any `Iterable`.
* `Map` is **not** a subtype of `Collection`; it stores key/value pairs and does not directly support `for-each` over entries without `entrySet()`/`keySet()`/`values()`.
* All standard collections are generic; raw types compile with unchecked warnings and lose type safety.

### B. Common `Collection` Methods
| Method | Behavior |
| :--- | :--- |
| `add(E e)` / `addAll(Collection<? extends E> c)` | Adds elements; returns `boolean` (`false` for `Set` duplicate). |
| `remove(Object o)` | Removes one matching element (uses `equals`); returns `boolean`. |
| `removeIf(Predicate<? super E> filter)` | Removes all elements matching predicate; default method on `Collection`. |
| `clear()` | Removes all elements; size becomes `0`. |
| `size()` / `isEmpty()` | Element count / whether count is zero. |
| `contains(Object o)` / `containsAll(Collection<?> c)` | Membership checks using `equals`. |
| `retainAll(Collection<?> c)` | Keeps only elements present in given collection. |
| `toArray()` / `toArray(T[] a)` | Copies collection to array. |
| `forEach(Consumer<? super E> action)` | Iterates elements; order depends on collection. |
| `stream()` / `parallelStream()` | Stream views over elements. |

* **Parameter types are often `Object`:** `contains(Object)`, `remove(Object)` accept any object; passing wrong type may compile (with generics, runtime check uses `equals`) and return false/no-op.
* **`equals`/`hashCode` contract:** Hash-based collections (`HashSet`, `HashMap` keys) rely on consistent `equals` and `hashCode`; violating contract breaks lookup/duplicates.
* **Ordering:** `List` is ordered/indexed; `Set` uniqueness; `Queue`/`Deque` head/tail; `Map` key-based.

### C. Immutable and Convenience Factories
* `List.of(...)`, `Set.of(...)`, `Map.of(...)`, `Map.ofEntries(...)` return **unmodifiable** collections.
  * `add`/`remove`/`set`/`put` on them throw `UnsupportedOperationException`.
  * They reject `null` elements/keys/values (`NullPointerException`).
* `Arrays.asList(array)` returns a fixed-size list backed by the array; `set` works, `add`/`remove` throw `UnsupportedOperationException`.
* **Diamond operator:** `List<String> list = new ArrayList<>();` infers generic type; raw type disables compile-time type checks.
* **Autoboxing:** Collections store objects; `List<Integer>` accepts `int` via boxing; removing `Integer` vs index differs for `List`.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `List<String> list = new ArrayList<>(); list.add("a");` | **Valid** | Generic type checks compile-time. |
| `list.add(5);` on `List<String>` | **Compiler Error** | Incompatible type `int` cannot convert to `String`. |
| `List.of("a").add("b");` | **Runtime Exception** | `UnsupportedOperationException`; immutable factory result. |
| `List.of("a", null);` | **Runtime Exception** | `NullPointerException`; factories disallow null elements. |
| `Arrays.asList("a", "b").add("c");` | **Runtime Exception** | Fixed-size list returned by `Arrays.asList`. |
| `Arrays.asList("a", "b").set(0, "x");` | **Valid output:** `[x, b]` | `set` allowed on fixed-size backed list. |
| `List<String> l = new ArrayList<>(); l.add("a"); l.remove(0);` | **Valid** | `remove(int index)` removes by position. |
| `List<String> l = List.of("a"); l.remove("a");` | **Runtime Exception** | Immutable list `remove` unsupported. |
| `Map<String,Integer> m = new HashMap<>(); m.put("a", 1);` | **Valid** | `Map` uses `put`, not `add`. |
| `Collection<String> c = new HashMap<String,String>();` | **Compiler Error** | `Map` does not implement `Collection`. |
| `Set<String> s = new HashSet<>(); s.add("a"); s.add("a");` | **Valid output size:** `1` | `Set` rejects duplicate. |
| `Collection<String> c = ...; c.add(null);` | **Valid for ArrayList/HashSet** | Many general collections allow `null`; `List.of`/`Set.of`/`Map.of` do not. |
| `Map.of("a", 1).put("b", 2);` | **Runtime Exception** | Immutable map. |
| Raw `List list = new ArrayList(); list.add("x"); list.add(1);` | **Compiles with warning** | Raw types lose generic type safety. |
| `Collection<String> c = new ArrayList<>(); c.forEach(System.out::println);` | **Valid** | Default `forEach` method inherited. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

public class CollectionApiDemo {
    public static void main(String[] args) {
        Collection<String> names = new ArrayList<>();
        names.add("Alice");
        names.add("Bob");
        System.out.println(names.contains("Bob")); // true
        System.out.println(names.size());           // 2

        names.removeIf(n -> n.startsWith("A"));
        System.out.println(names);                 // [Bob]

        String[] array = names.toArray(new String[0]);
        System.out.println(array.length);           // 1
    }
}
```

### B. Immutable Factories and `Arrays.asList`
```java
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class FactoryDemo {
    public static void main(String[] args) {
        List<String> fixed = Arrays.asList("a", "b");
        fixed.set(1, "c");
        System.out.println(fixed); // [a, c]
        // fixed.add("d"); // UnsupportedOperationException

        List<Integer> immutable = List.of(1, 2, 3);
        Set<String> set = Set.of("x", "y");
        Map<String, Integer> map = Map.of("one", 1, "two", 2);

        System.out.println(immutable); // [1, 2, 3]
        System.out.println(set);       // [x, y] (order unspecified)
        System.out.println(map);       // {one=1, two=2} (order unspecified)
    }
}
```

### C. Edge Cases and Traps
```java
import java.util.ArrayList;
import java.util.List;

public class CollectionTraps {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("a");
        list.add("b");
        list.add("a");

        list.remove("a"); // removes first matching element -> [b, a]
        System.out.println(list); // [b, a]

        List<String> single = new ArrayList<>();
        single.add("x");
        single.remove(0); // index removal
        System.out.println(single.isEmpty()); // true

        // Constructor with wrong generic type:
        // List<String> bad = new ArrayList<Integer>(); // DOES NOT COMPILE
    }
}
```
