# Reviewing Collection Types (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: Selecting collection types, comparing implementations, ordering/null/duplicate rules, mutability, and exam review traps.

---

## 1. Core Concepts & Exam Rules

### A. Choose the Interface First
| Requirement | Interface | Common Implementations | Key Notes |
| :--- | :--- | :--- | :--- |
| Indexed, ordered, duplicates allowed | `List` | `ArrayList`, `LinkedList` | `ArrayList` for fast random access; `LinkedList` for end operations and `Deque` behavior. |
| Unique elements | `Set` | `HashSet`, `LinkedHashSet`, `TreeSet` | No index access; duplicates rejected by `equals`/`hashCode` or comparison. |
| FIFO / priority queue | `Queue` | `LinkedList`, `PriorityQueue`, `ArrayDeque` | `Queue` retrieval methods have throw-versus-return variants. |
| Double-ended queue / stack | `Deque` | `ArrayDeque`, `LinkedList` | Prefer `ArrayDeque` for stacks and queues; `ArrayDeque` rejects `null`. |
| Key-to-value mapping | `Map` | `HashMap`, `LinkedHashMap`, `TreeMap` | `Map` is **not** a `Collection`; keys are unique, values may duplicate. |
| Sorted order | `SortedSet` / `SortedMap` | `TreeSet`, `TreeMap` | Sorted by natural order or `Comparator`; `NavigableSet`/`NavigableMap` add range/search methods. |
| Insertion/encounter order | `LinkedHashSet`, `LinkedHashMap` | — | Preserve insertion order and support Java 21 sequenced operations. |
| Thread-safe access | Concurrent collections | `ConcurrentHashMap`, `ConcurrentLinkedQueue`, `CopyOnWriteArrayList` | Standard `ArrayList`/`HashMap`/`HashSet` are not thread-safe. |

### B. Implementation Comparison

#### Lists
| Implementation | Ordering | Random Access | Null Elements | Notes |
| :--- | :--- | :--- | :---: | :--- |
| `ArrayList` | Index/insertion order | Fast `get`/`set` (O(1)) | Yes | Growth is automatic; middle insert/remove is O(n). |
| `LinkedList` | Index/insertion order | Slow indexed access (O(n)) | Yes | Also implements `Deque`; O(1) end operations. |
| `Vector` | Index/insertion order | Synchronized methods | Yes | Legacy; prefer `ArrayList` or concurrent collections. |
| `Stack` | LIFO (extends `Vector`) | Inherited list access | Yes | Legacy; prefer `Deque`/`ArrayDeque`. |

* **`new ArrayList<>(10)`:** The argument is initial capacity, **not size**; a new list still has size `0`.
* **`Arrays.asList(...)`:** Returns a fixed-size list backed by the array; `set` works, `add`/`remove` throw `UnsupportedOperationException`.
* **`List.of(...)` / `List.copyOf(...)`:** Return immutable lists; mutating methods throw `UnsupportedOperationException`.

#### Sets
| Implementation | Ordering | Null Elements | Uniqueness Basis | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `HashSet` | Unspecified | One `null` | `hashCode`/`equals` | Fast average lookup. |
| `LinkedHashSet` | Insertion order | One `null` | `hashCode`/`equals` | Predictable iteration; implements `SequencedSet`. |
| `TreeSet` | Sorted (natural/comparator) | No (unless comparator handles null) | `compareTo`/`Comparator` | Implements `NavigableSet`; O(log n). |
| `EnumSet` | Enum declaration order | No | Enum identity | Specialized, efficient set for one enum type. |

#### Maps
| Implementation | Ordering | Null Keys | Null Values | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `HashMap` | Unspecified | One `null` key | Multiple `null` values | O(1) average lookup. |
| `LinkedHashMap` | Insertion/access order | One `null` key | Multiple `null` values | Implements `SequencedMap`; deterministic iteration. |
| `TreeMap` | Sorted by key | No (natural ordering) | Yes | Implements `NavigableMap`; O(log n). |
| `Hashtable` | Unspecified | No | No | Legacy synchronized map; prefer `ConcurrentHashMap`. |
| `ConcurrentHashMap` | Unspecified | No | No | Thread-safe; weakly consistent iterators. |

#### Queues and Deques
| Implementation | Ordering | Null Elements | Notes |
| :--- | :--- | :---: | :--- |
| `ArrayDeque` | Insertion order at both ends | No | Fast resizable deque/stack/queue; rejects `null`. |
| `LinkedList` | Insertion order | Yes | Implements `List` and `Deque`; higher overhead. |
| `PriorityQueue` | Priority heap order on retrieval | No | Iteration order is not guaranteed sorted; reject `null`. |
| `ConcurrentLinkedQueue` | FIFO | No | Unbounded thread-safe queue. |

### C. Cross-Cutting Rules and Exam Traps
* **`Map` vs. `Collection`:** `Map` does not extend `Collection`; it cannot be assigned to `Collection` or iterated directly with for-each (iterate `keySet()`, `values()`, or `entrySet()`).
* **Uniqueness:** Lists allow duplicates; Sets reject duplicates; Maps have unique keys but duplicate values.
* **Ordering:** `Hash*` classes have unspecified iteration order; `LinkedHash*` preserve encounter order; `Tree*` sort; `PriorityQueue` only guarantees priority retrieval order.
* **Equality:** `List.equals` is order-sensitive; `Set.equals` is order-insensitive; `Map.equals` compares key-value mappings. `TreeSet`/`TreeMap` use comparison (`compareTo`/`Comparator`), not `equals`, to determine uniqueness.
* **Null restrictions:** `TreeSet`/`TreeMap` (natural ordering), `ArrayDeque`, `PriorityQueue`, `Hashtable`, `ConcurrentHashMap`, and immutable factories (`List.of`, `Set.of`, `Map.of`) reject `null`. `HashMap` allows one `null` key; `ArrayList`/`LinkedList` and `HashSet`/`LinkedHashSet` allow `null` elements/values.
* **Modifying while iterating:** Most non-concurrent collections have fail-fast iterators and may throw `ConcurrentModificationException` when structurally modified outside the iterator. Use `Iterator.remove`, `removeIf`, or concurrent collections.
* **Backed views:** `keySet()`, `values()`, `entrySet()`, `subList()`, and `TreeSet` range views reflect changes to the underlying collection. `List.of`/`Set.of`/`Map.of` are immutable factories, while `Collections.unmodifiable*` returns views.
* **Sequenced operations (Java 21):** `List`, `Deque`, `LinkedHashSet`, `TreeSet`, `LinkedHashMap`, and `TreeMap` support first/last/reversed operations. `HashSet` and `HashMap` are not sequenced.
* **Mutable keys/elements:** Avoid mutating fields used in `equals`/`hashCode` or comparisons while an object is in a hash-based or sorted collection/map.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Collection<String> c = new HashMap<>();` | **Compiler Error** | `Map` does not implement `Collection`. |
| `List<String> list = new ArrayList<>(); list.add("a"); list.add("a");` | **Valid output size:** `2` | Lists allow duplicates. |
| `Set<String> set = new HashSet<>(); set.add("a"); set.add("a");` | **Valid output size:** `1` | Sets reject duplicates. |
| `Map<String,Integer> map = new HashMap<>(); map.put("a", 1); map.put("a", 2);` | **Valid output size:** `1` | Duplicate key replaces value. |
| `new ArrayList<String>().size()` after `new ArrayList<>(10)` | **Valid output:** `0` | Constructor argument is initial capacity, not element count. |
| `Arrays.asList("a", "b").set(0, "x");` | **Valid output:** `[x, b]` | Fixed-size backed list supports `set`. |
| `Arrays.asList("a", "b").add("c");` | **Runtime Exception** | `UnsupportedOperationException`. |
| `List.of("a").add("b");` | **Runtime Exception** | Immutable factory list. |
| `new HashSet<>().add(null);` | **Valid** | `HashSet` permits one `null`. |
| `new TreeSet<String>().add(null);` | **Runtime Exception** | `NullPointerException` with natural ordering. |
| `new ArrayDeque<String>().add(null);` | **Runtime Exception** | `NullPointerException`; `ArrayDeque` rejects nulls. |
| `new HashMap<>().put(null, null);` | **Valid** | `HashMap` allows one null key and null values. |
| `new ConcurrentHashMap<>().put(null, 1);` | **Runtime Exception** | `NullPointerException`; no null keys/values. |
| `new TreeMap<String,Integer>().put(null, 1);` | **Runtime Exception** | `NullPointerException` with natural ordering. |
| `new PriorityQueue<Integer>().add(null);` | **Runtime Exception** | `NullPointerException`; priority queue rejects null. |
| `new LinkedHashSet<>(List.of("b", "a"))` iteration order | **Valid output:** `[b, a]` | Preserves insertion/source iteration order. |
| `new HashMap<>()` iteration order | **Unspecified** | Hash-based iteration order is not guaranteed. |
| `List<Integer> l = new ArrayList<>(List.of(10, 20)); l.remove(0);` | **Valid output:** `[20]` | `remove(int)` removes by index. |
| `List<Integer> l = new ArrayList<>(List.of(10, 20)); l.remove(Integer.valueOf(10));` | **Valid output:** `[20]` | `remove(Object)` removes matching value. |
| `Collections.unmodifiableList(new ArrayList<>(List.of("a"))).add("b");` | **Runtime Exception** | `UnsupportedOperationException` on unmodifiable view. |
| `TreeSet<String> t = new TreeSet<>(Comparator.reverseOrder()); t.addAll(List.of("a", "b"));` | **Valid output iteration:** `[b, a]` | Sorted set uses supplied descending comparator. |
| Trying to assign `HashMap` to `SequencedMap` | **Compiler Error** | `HashMap` does not implement `SequencedMap`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Choosing Collection Types
```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class CollectionSelectionDemo {
    public static void main(String[] args) {
        List<String> history = new ArrayList<>();
        history.add("login");
        history.add("view");
        history.add("login"); // duplicates allowed
        System.out.println(history); // [login, view, login]

        Set<String> unique = new LinkedHashSet<>(history);
        System.out.println(unique); // [login, view]

        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String action : history) {
            counts.merge(action, 1, Integer::sum);
        }
        System.out.println(counts); // {login=2, view=1}

        Deque<String> queue = new ArrayDeque<>();
        queue.addLast("first");
        queue.addLast("second");
        System.out.println(queue.pollFirst()); // first
        System.out.println(queue);             // [second]
    }
}
```

### B. Mutable vs. Fixed-Size vs. Immutable
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

public class MutabilityDemo {
    public static void main(String[] args) {
        List<String> mutable = new ArrayList<>(List.of("a", "b"));
        mutable.add("c");
        System.out.println(mutable); // [a, b, c]

        List<String> fixed = Arrays.asList("a", "b");
        fixed.set(0, "x");
        System.out.println(fixed); // [x, b]

        List<String> immutable = List.of("a", "b");
        System.out.println(immutable); // [a, b]

        List<String> view = Collections.unmodifiableList(mutable);
        mutable.add("d");
        System.out.println(view); // [a, b, c, d] (view reflects backing list)
    }
}
```

### C. Review Traps: Nulls, Ordering, and Iteration
```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class CollectionReviewTraps {
    public static void main(String[] args) {
        // Capacity is not size
        List<String> capacityOnly = new ArrayList<>(10);
        System.out.println(capacityOnly.size()); // 0

        // HashMap allows null; TreeMap natural ordering does not
        Map<String, Integer> hash = new HashMap<>();
        hash.put(null, 1);
        System.out.println(hash.get(null)); // 1

        // Deterministic order with LinkedHashMap
        Map<String, Integer> linked = new LinkedHashMap<>();
        linked.put("b", 2);
        linked.put("a", 1);
        System.out.println(linked); // {b=2, a=1}

        // Sorted order with TreeMap
        Map<String, Integer> sorted = new TreeMap<>(Comparator.naturalOrder());
        sorted.put("b", 2);
        sorted.put("a", 1);
        System.out.println(sorted); // {a=1, b=2}

        // Structural modification during for-each
        // for (String key : hash.keySet()) {
        //     hash.remove(key); // ConcurrentModificationException possible
        // }

        // Immutable list mutation
        List<String> immutable = List.of("a");
        // immutable.add("b"); // UnsupportedOperationException

        // TreeSet natural ordering does not allow null
        // new TreeSet<String>().add(null); // NullPointerException
    }
}
```
