# Using the Set Interface (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: `Set` uniqueness, `HashSet`/`LinkedHashSet`/`TreeSet`, ordering, equality contracts, and traps.

---

## 1. Core Concepts & Exam Rules

### A. `Set` Characteristics
* A `Collection` that **does not allow duplicate elements** (determined by `equals`/`hashCode` or comparison).
* No positional index access: no `get(int)` or `set(int, E)`.
* **Insertion order:** Only `LinkedHashSet` guarantees insertion order; `HashSet` order is unspecified.
* **Sorted order:** `TreeSet` maintains natural/comparator ordering; `SortedSet`/`NavigableSet` provide range methods.
* `Set.add(e)` returns `false` if the element is already present.
* Set equality is order-independent: two sets are equal if they contain the same elements.

### B. Set Implementations
| Implementation | Ordering | Underlying Structure | Null Elements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `HashSet` | Unspecified | Hash table | One `null` allowed | O(1) average add/contains/remove; relies on `hashCode`/`equals`. |
| `LinkedHashSet` | Insertion order | Hash table + linked list | One `null` allowed | Slightly slower than `HashSet`; predictable iteration order. |
| `TreeSet` | Sorted (natural/comparator) | Red-black tree | **No `null`** (natural ordering; comparator may allow if handles null) | O(log n); implements `NavigableSet`; uses `compareTo`/`Comparator`, not `equals` for uniqueness. |
| `EnumSet` | Enum declaration order | Bit vector | No `null` | Efficient specialized set for enum constants. |

* **`Set.of(...)`:** Immutable set factory; rejects duplicates? `Set.of("a","a")` throws `IllegalArgumentException`; rejects `null` with `NullPointerException`.
* **Uniqueness contract:** `HashSet`/`LinkedHashSet` use `hashCode` + `equals`; if `equals` is true but hash codes differ, duplicates may not be detected correctly. `TreeSet` uses `compareTo`/`compare` returning `0` for duplicates.
* **Specialized methods:**
  * `TreeSet`: `first()`, `last()`, `headSet(to)`, `tailSet(from)`, `subSet(from, to)`, `ceiling`, `floor`, `higher`, `lower`, `pollFirst`, `pollLast`, `descendingSet()`.
  * Range views (`headSet` etc.) are backed by the original set; modifications affect both (where supported).

---

### C. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Set<String> s = new HashSet<>(); s.add("a"); s.add("a");` | **Valid output size:** `1` | Duplicate rejected. |
| `Set<Integer> s = new HashSet<>(); s.add(1); s.add(1);` | **Valid output size:** `1` | Autoboxed duplicate equal. |
| `new HashSet<>().add(null);` | **Valid** | `HashSet` permits one null element. |
| `new TreeSet<String>().add(null);` | **Runtime Exception** | `NullPointerException`; TreeSet natural ordering rejects null. |
| `new TreeSet<>(Comparator.nullsFirst(Comparator.naturalOrder())).add(null);` | **Valid** | Comparator handles null explicitly. |
| `Set.of("a", "a");` | **Runtime Exception** | `IllegalArgumentException` for duplicate elements in factory. |
| `Set.of("a", null);` | **Runtime Exception** | `NullPointerException`. |
| `HashSet<String> s = new HashSet<>(); s.add("a"); s.get(0);` | **Compiler Error** | `Set` has no index/get method. |
| `TreeSet<Integer> t = new TreeSet<>(List.of(3, 1, 2));` | **Valid output:** `[1, 2, 3]` | TreeSet sorts elements. |
| `LinkedHashSet<String> l = new LinkedHashSet<>(); l.add("b"); l.add("a");` | **Valid output:** `[b, a]` | Preserves insertion order. |
| `class Bad { int x; } Set<Bad> s = new HashSet<>(); s.add(new Bad()); s.add(new Bad());` | **Valid output size:** `2` | Default `Object.equals`/`hashCode` treats distinct objects as different. |
| `TreeSet<String> t = new TreeSet<>(); t.add("b"); t.add("a"); t.first();` | **Valid output:** `"a"` | Sorted ascending. |
| `new TreeSet<>().first();` on empty set | **Runtime Exception** | `NoSuchElementException`. |
| `Set<String> s = Set.of("a"); s.add("b");` | **Runtime Exception** | Immutable set; `UnsupportedOperationException`. |
| `new LinkedHashSet<>(Set.of("a", "b")).add("c");` | **Valid** | Creates a mutable copy; iteration order follows the source set's iteration order followed by `"c"`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;
import java.util.TreeSet;

public class SetDemo {
    public static void main(String[] args) {
        Set<String> hash = new HashSet<>();
        hash.add("red");
        hash.add("green");
        hash.add("red");
        System.out.println(hash.size()); // 2

        Set<String> linked = new LinkedHashSet<>();
        linked.add("third");
        linked.add("first");
        linked.add("second");
        System.out.println(linked); // [third, first, second]

        TreeSet<Integer> sorted = new TreeSet<>();
        sorted.add(30);
        sorted.add(10);
        sorted.add(20);
        System.out.println(sorted);      // [10, 20, 30]
        System.out.println(sorted.first()); // 10
        System.out.println(sorted.last());  // 30
    }
}
```

### B. TreeSet Navigation and Range Views
```java
import java.util.TreeSet;

public class TreeSetDemo {
    public static void main(String[] args) {
        TreeSet<Integer> nums = new TreeSet<>();
        nums.add(10);
        nums.add(20);
        nums.add(30);
        nums.add(40);

        System.out.println(nums.headSet(30)); // [10, 20] (exclusive)
        System.out.println(nums.tailSet(20)); // [20, 30, 40] (inclusive)
        System.out.println(nums.subSet(15, 40)); // [20, 30]
        System.out.println(nums.ceiling(25)); // 30
        System.out.println(nums.floor(25));   // 20
        System.out.println(nums.higher(20));  // 30
        System.out.println(nums.lower(20));   // 10
    }
}
```

### C. Edge Cases and Traps
```java
import java.util.HashSet;
import java.util.Set;
import java.util.TreeSet;

public class SetTraps {
    public static void main(String[] args) {
        Set<String> names = new HashSet<>();
        names.add("A");
        names.add("A");
        System.out.println(names.size()); // 1

        // Immutable factory:
        // Set.of("x", "x"); // IllegalArgumentException: duplicate element
        // Set.of("x").add("y"); // UnsupportedOperationException

        TreeSet<String> tree = new TreeSet<>();
        tree.add("beta");
        tree.add("alpha");
        System.out.println(tree); // [alpha, beta]
        // tree.add(null); // NullPointerException

        // Set doesn't support index access:
        // tree.get(0); // DOES NOT COMPILE
    }
}
```
