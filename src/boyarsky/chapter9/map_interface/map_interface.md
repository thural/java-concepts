# Using the Map Interface (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: `Map` methods, key/value semantics, implementations, atomic-style convenience methods, and traps.

---

## 1. Core Concepts & Exam Rules

### A. `Map` Fundamentals
* `Map<K,V>` maps **unique keys** to values; not a `Collection` and does not extend `Iterable`.
* **Key uniqueness:** Keys determined by `equals`/`hashCode` (hash maps) or `compareTo`/`Comparator` (sorted maps).
* **Values can duplicate; keys cannot.** Keys and values may be `null` depending on implementation: `HashMap` allows one `null` key and multiple `null` values, `TreeMap` rejects `null` keys under natural ordering but allows `null` values, and immutable factories (`Map.of`) reject `null` keys and values.
* **Views:** `keySet()`, `values()`, `entrySet()` return backed views; changes to the map are reflected in views and `remove`/`clear` on views can modify the map (where supported).
* **Map equality:** Two maps equal if they contain the same key-value mappings (order not relevant).

### B. Core `Map` Methods
| Method | Behavior |
| :--- | :--- |
| `put(K key, V value)` | Stores/replaces mapping; returns previous value or `null`. |
| `putIfAbsent(K key, V value)` | Puts only if key absent/not mapped; returns current/new value. |
| `get(Object key)` | Returns value or `null` if absent. |
| `getOrDefault(K key, V defaultValue)` | Returns mapped value or default if absent. |
| `remove(Object key)` / `remove(Object key, Object value)` | Removes mapping (two-arg removes only if current value matches). |
| `containsKey(Object key)` / `containsValue(Object value)` | Membership tests. |
| `replace(K key, V value)` / `replace(K,V,old,new)` | Replaces existing mapping only. |
| `merge(K key, V value, BiFunction<V,V,V> remapping)` | If absent stores value; if present combines existing/new and stores (or removes if remapping returns null). |
| `compute`, `computeIfAbsent`, `computeIfPresent` | Function-based mapping updates. |
| `forEach(BiConsumer<? super K, ? super V>)` | Iterates entries. |
| `size()`, `isEmpty()`, `clear()`, `putAll()` | Size/clear/bulk insert. |

* **`keySet()` / `values()` / `entrySet()`:** `entrySet()` gives `Map.Entry` objects (`getKey`, `getValue`, `setValue`).

### C. Implementations
| Implementation | Ordering | Nulls | Notes |
| :--- | :--- | :--- | :--- |
| `HashMap` | Unspecified | 1 null key, multiple null values | O(1) average; uses `hashCode`/`equals`. |
| `LinkedHashMap` | Insertion/access order | Same as HashMap | Preserves insertion order (or access order if constructed with `accessOrder=true`). |
| `TreeMap` | Sorted by key | No null keys (unless comparator handles null); null values allowed? TreeMap allows null values; natural ordering rejects null keys | Implements `SortedMap`/`NavigableMap`; O(log n). |
| `Hashtable` | Unspecified (legacy) | No null keys/values | Legacy synchronized; prefer `ConcurrentHashMap`/`HashMap`. |
| `ConcurrentHashMap` | Unspecified | No null keys/values | Thread-safe; weak consistency iterators. |

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Map<String,Integer> m = new HashMap<>(); m.put("a", 1); m.put("a", 2);` | **Valid output:** `{a=2}` | Same key replaces previous value; `put` returns previous `1` on second call. |
| `m.putIfAbsent("a", 3);` after `("a",2)` | **Valid output:** `2` returned; value stays `2` | Existing mapping not replaced. |
| `m.getOrDefault("z", 0)` | **Valid output:** `0` | Default returned if absent. |
| `m.get("missing")` | **Valid output:** `null` | Absent key returns null. |
| `Map.of("a", 1).put("b", 2);` | **Runtime Exception** | Immutable map; `UnsupportedOperationException`. |
| `Map.of("a", null);` | **Runtime Exception** | `NullPointerException`; immutable factories reject null keys/values. |
| `new HashMap<>().put(null, null);` | **Valid** | HashMap allows one null key and null values. |
| `new TreeMap<>().put(null, "x");` | **Runtime Exception** | `NullPointerException` (natural ordering cannot compare null). |
| `new ConcurrentHashMap<>().put(null, "x");` | **Runtime Exception** | `NullPointerException`; ConcurrentHashMap disallows nulls. |
| `TreeMap<String,Integer> t = new TreeMap<>(Map.of("b",2,"a",1));` | **Valid output iteration:** `a=1, b=2` | Sorted by key. |
| `LinkedHashMap<String,Integer> l = new LinkedHashMap<>(); l.put("b",1); l.put("a",2);` | **Valid output iteration:** `b=1, a=2` | Insertion order. |
| `Map<String,Integer> m = new TreeMap<>(); m.put("a", 1); m.replace("a", 1, 2);` | **Valid output:** `a=2` | Two-arg replace only if old value matches. |
| `m.replace("missing", 1, 2);` | **Valid output:** `false` | No mapping; no change. |
| `m.computeIfAbsent("k", k -> null);` | **Valid; no mapping added** | Remapping function returning null means no mapping. |
| `m.merge("k", null, (a, b) -> b);` | **Runtime Exception** | `Map.merge` rejects a `null` value argument with `NullPointerException`. |
| `Map<String,Integer> m = new HashMap<>(Map.of("a", 1)); for (String key : m.keySet()) m.remove(key);` | **Runtime Exception** | `ConcurrentModificationException` while structurally modifying the map during view iteration (except via the iterator's `remove` or `removeIf`). |
| `List<Integer> values = m.values();` | **Compiler Error** | `values()` returns `Collection<V>`, not `List<V>`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax
```java
import java.util.LinkedHashMap;
import java.util.Map;

public class MapDemo {
    public static void main(String[] args) {
        Map<String, Integer> scores = new LinkedHashMap<>();
        System.out.println(scores.put("Alice", 90)); // null (no previous value)
        scores.put("Bob", 80);
        System.out.println(scores.put("Alice", 95)); // 90 (previous value)
        System.out.println(scores);                  // {Alice=95, Bob=80}

        System.out.println(scores.getOrDefault("Cara", 0)); // 0
        System.out.println(scores.containsKey("Bob"));      // true
        scores.putIfAbsent("Bob", 70);
        System.out.println(scores.get("Bob"));              // 80

        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + "=" + entry.getValue());
        }
    }
}
```

### B. Compute, Merge, and View Operations
```java
import java.util.LinkedHashMap;
import java.util.Map;

public class MapComputeDemo {
    public static void main(String[] args) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        String[] words = {"a", "b", "a", "c", "a"};

        for (String word : words) {
            counts.merge(word, 1, Integer::sum);
        }
        System.out.println(counts); // {a=3, b=1, c=1}

        counts.computeIfAbsent("d", k -> 10);
        counts.computeIfPresent("b", (k, v) -> v + 5);
        System.out.println(counts); // {a=3, b=6, c=1, d=10}

        counts.compute("c", (k, v) -> v == null ? 0 : null); // remove mapping
        System.out.println(counts.containsKey("c")); // false
    }
}
```

### C. Edge Cases and Traps
```java
import java.util.HashMap;
import java.util.Map;
import java.util.TreeMap;

public class MapTraps {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put(null, 1);
        System.out.println(map.get(null)); // 1

        TreeMap<String, Integer> tree = new TreeMap<>();
        tree.put("b", 2);
        tree.put("a", 1);
        System.out.println(tree); // {a=1, b=2}

        // map.keySet() is a Set view, not a copy:
        var keys = map.keySet();
        map.put("x", 9);
        System.out.println(keys.contains("x")); // true

        // Concurrent modification during for-each:
        // for (String k : tree.keySet()) tree.remove(k); // ConcurrentModificationException

        // String key lookup with wrong generic type? Legacy raw map can fail at runtime;
        // generic map safety:
        // Map<String,Integer> bad = new TreeMap<>(); bad.put(null, 1); // NPE
    }
}
```
