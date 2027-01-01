# Working with Sequenced Collections (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: Java 21 `SequencedCollection`, `SequencedSet`, and `SequencedMap` APIs, first/last operations, reversed views, and traps.

---

## 1. Core Concepts & Exam Rules

### A. Sequenced Interfaces and Hierarchy (Java 21)

```text
SequencedCollection<E> extends Collection<E>
 ├── List<E>
 ├── Deque<E> (also extends Queue<E>)
 └── SequencedSet<E> extends Set<E>
      ├── SortedSet<E> -> NavigableSet<E>
      └── LinkedHashSet<E>

SequencedMap<K,V> extends Map<K,V>
 ├── LinkedHashMap<K,V>
 └── SortedMap<K,V> -> NavigableMap<K,V>
```

* **`List`** extends `SequencedCollection`; `ArrayList` and `LinkedList` gain first/last and reversed-view operations.
* **`Deque`** extends both `Queue` and `SequencedCollection`.
* **`SequencedSet`** extends `Set` and `SequencedCollection`; `LinkedHashSet` and sorted sets are sequenced.
* **`SequencedMap`** extends `Map`; `LinkedHashMap` and sorted maps (`TreeMap`) are sequenced maps.
* **Not sequenced:** `HashMap`, `HashSet`, and plain `Collection` do not define an encounter order through these interfaces.
* **Explicit interface references are valid:**
  * `SequencedCollection<String> c = new ArrayList<>();`
  * `SequencedSet<String> s = new LinkedHashSet<>();`
  * `SequencedMap<String, Integer> m = new LinkedHashMap<>();`

### B. `SequencedCollection` and `SequencedSet` Methods
| Method | Behavior |
| :--- | :--- |
| `addFirst(E e)` | Adds element at the front. |
| `addLast(E e)` | Adds element at the end. |
| `getFirst()` | Returns first element; throws `NoSuchElementException` if empty. |
| `getLast()` | Returns last element; throws `NoSuchElementException` if empty. |
| `removeFirst()` | Removes and returns first element; throws `NoSuchElementException` if empty. |
| `removeLast()` | Removes and returns last element; throws `NoSuchElementException` if empty. |
| `reversed()` | Returns a reverse-ordered **view** of the collection. |

* **Empty behavior:** `getFirst`/`getLast`/`removeFirst`/`removeLast` throw `NoSuchElementException`, not `IndexOutOfBoundsException`.
* **Immutable/unmodifiable collections:** Mutating methods such as `addFirst`, `addLast`, `removeFirst`, and `removeLast` throw `UnsupportedOperationException`.
* **`List` relation:** `getFirst()` is equivalent to `get(0)` when non-empty; `getLast()` is `get(size() - 1)`. Indexing still works as before.
* **`Deque` relation:** First/last methods align with deque ends; `Deque.pollFirst()`/`pollLast()` still return `null` when empty instead of throwing.
* **`LinkedHashSet`:** Maintains insertion order; `addFirst`/`addLast` place elements at the front/back.
* **`TreeSet`:** Maintains sorted order; first/last reflect comparator order. `reversed()` yields a descending view.
* **Null support:** `ArrayDeque` rejects `null`; `LinkedList` and `ArrayList` allow `null` elements.

### C. `SequencedMap` Methods
| Method | Behavior |
| :--- | :--- |
| `putFirst(K key, V value)` | Adds or moves a mapping to the front (where supported). |
| `putLast(K key, V value)` | Adds or moves a mapping to the end (where supported). |
| `firstEntry()` / `lastEntry()` | Returns first/last `Map.Entry` or `null` if empty. |
| `pollFirstEntry()` / `pollLastEntry()` | Removes and returns first/last entry, or `null` if empty. |
| `reversed()` | Returns a reverse-ordered `SequencedMap` view. |
| `sequencedKeySet()` | Returns a `SequencedSet` view of keys. |
| `sequencedValues()` | Returns a `SequencedCollection` view of values. |
| `sequencedEntrySet()` | Returns a `SequencedSet` view of entries. |

* **`LinkedHashMap`:** Supports entry-order operations; `putFirst`/`putLast` add or reposition mappings and return the previous value (or `null`).
* **`TreeMap` / sorted maps:** `firstEntry`, `lastEntry`, `reversed`, and sequenced views work, but **`putFirst` and `putLast` throw `UnsupportedOperationException`** because key order is governed by sorting, not insertion position.
* **`reversed()` is a live view:** Changes made through the reversed view are reflected in the original collection/map (and vice versa), where mutation is supported. It is not an independent copy.
* **Reversed view orientation:** `reversed().addFirst(...)` adds at the **end** of the original sequence; `reversed().addLast(...)` adds at the **front** of the original sequence.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `List<String> l = new ArrayList<>(List.of("b")); l.addFirst("a"); l.addLast("c");` | **Valid output:** `[a, b, c]` | Java 21 `List` extends `SequencedCollection`. |
| `List<String> l = new ArrayList<>(List.of("a", "b")); l.getFirst();` | **Valid output:** `a` | First element of non-empty list. |
| `new ArrayList<String>().getFirst();` | **Runtime Exception** | `NoSuchElementException` on empty sequenced collection. |
| `List.of("a", "b").addFirst("z");` | **Runtime Exception** | `UnsupportedOperationException` on immutable list. |
| `List.of("a", "b").reversed();` | **Valid output:** `[b, a]` | Returns an immutable reverse-order view. |
| `List<String> l = new ArrayList<>(List.of("a", "b")); l.reversed().addFirst("z");` | **Valid output:** `[a, b, z]` | Adding to the front of the reversed view adds to the end of the original. |
| `Deque<String> d = new ArrayDeque<>(); d.addFirst(null);` | **Runtime Exception** | `NullPointerException`; `ArrayDeque` rejects nulls. |
| `Deque<String> d = new ArrayDeque<>(); d.getFirst();` | **Runtime Exception** | `NoSuchElementException` on empty deque. |
| `LinkedHashSet<String> s = new LinkedHashSet<>(); s.addFirst("a"); s.addLast("b"); s.addFirst("c");` | **Valid output:** `[c, a, b]` | Insertion order with front/end additions. |
| `LinkedHashSet<String> s = new LinkedHashSet<>(List.of("a", "b")); s.reversed();` | **Valid output view:** `[b, a]` | Reverse-order view of insertion order. |
| `Set<String> s = new HashSet<>(); s.getFirst();` | **Compiler Error** | `HashSet` is not a `SequencedCollection`/`SequencedSet`. |
| `SequencedSet<String> s = new HashSet<>();` | **Compiler Error** | `HashSet` does not implement `SequencedSet`. |
| `LinkedHashMap<String,Integer> m = new LinkedHashMap<>(); m.putFirst("a", 1); m.putLast("b", 2);` | **Valid output:** `{a=1, b=2}` | `LinkedHashMap` supports sequenced entry order. |
| `m.putFirst("b", 20);` after the map contains `{a=1, b=2}` | **Valid output:** `{b=20, a=1}` | Existing mapping is moved to the front with the new value. |
| `new LinkedHashMap<String,Integer>().firstEntry();` | **Valid output:** `null` | Returns `null` when the map is empty. |
| `new TreeMap<String,Integer>().putFirst("a", 1);` | **Runtime Exception** | `UnsupportedOperationException`; sorted map order cannot be changed via insertion position. |
| `TreeMap<String,Integer> t = new TreeMap<>(Map.of("b", 2, "a", 1)); t.reversed();` | **Valid output view:** `{b=2, a=1}` | Reverse-order view of sorted map. |
| `Map<String,Integer> m = new HashMap<>(); m.firstEntry();` | **Compiler Error** | `HashMap`/`Map` is not a `SequencedMap`. |
| `new LinkedHashMap<String,Integer>().pollFirstEntry();` | **Valid output:** `null` | Returns `null` when empty instead of throwing. |

---

## 2. Code Snippets & Edge-Case Examples

### A. `SequencedCollection` with `List`
```java
import java.util.ArrayList;
import java.util.List;

public class SequencedListDemo {
    public static void main(String[] args) {
        List<String> items = new ArrayList<>(List.of("b", "c"));
        items.addFirst("a");
        items.addLast("d");
        System.out.println(items);                    // [a, b, c, d]
        System.out.println(items.getFirst());         // a
        System.out.println(items.getLast());          // d

        System.out.println(items.reversed());         // [d, c, b, a]
        System.out.println(items.removeFirst());      // a
        System.out.println(items.removeLast());       // d
        System.out.println(items);                    // [b, c]
    }
}
```

### B. `SequencedSet` and Reversed Views
```java
import java.util.LinkedHashSet;

public class SequencedSetDemo {
    public static void main(String[] args) {
        LinkedHashSet<String> set = new LinkedHashSet<>();
        set.addLast("b");
        set.addFirst("a");
        set.addLast("c");
        System.out.println(set);          // [a, b, c]
        System.out.println(set.reversed()); // [c, b, a]

        // Mutating the reversed view mutates the original set
        set.reversed().addFirst("d");     // adds "d" to the end of original
        System.out.println(set);          // [a, b, c, d]
    }
}
```

### C. `SequencedMap` with `LinkedHashMap`
```java
import java.util.LinkedHashMap;

public class SequencedMapDemo {
    public static void main(String[] args) {
        LinkedHashMap<String, Integer> scores = new LinkedHashMap<>();
        scores.putFirst("Bob", 80);
        scores.putLast("Cara", 90);
        scores.putFirst("Alice", 95);

        System.out.println(scores);                  // {Alice=95, Bob=80, Cara=90}
        System.out.println(scores.firstEntry());     // Alice=95
        System.out.println(scores.lastEntry());      // Cara=90
        System.out.println(scores.reversed());       // {Cara=90, Bob=80, Alice=95}
        System.out.println(scores.sequencedKeySet()); // [Alice, Bob, Cara]
    }
}
```

### D. Edge Cases: Sorted Maps and Immutable Views
```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class SequencedTraps {
    public static void main(String[] args) {
        TreeMap<String, Integer> sorted = new TreeMap<>(Map.of("b", 2, "a", 1));
        System.out.println(sorted.reversed()); // {b=2, a=1}
        System.out.println(sorted.firstEntry()); // a=1

        // DOES NOT COMPILE: HashSet is not sequenced
        // HashSet<String> set = new HashSet<>();
        // set.getFirst();

        // Runtime UnsupportedOperationException on immutable list
        // List.of("a", "b").addFirst("z");

        // Runtime UnsupportedOperationException on sorted map
        // sorted.putFirst("c", 3);

        List<String> immutable = List.of("a", "b");
        System.out.println(immutable.reversed()); // [b, a]
    }
}
```
