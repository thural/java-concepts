# Concurrent Collections (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: `ConcurrentHashMap`, concurrent skip-list collections, copy-on-write collections, blocking/nonblocking queues, `Collections.synchronized...` wrappers, and iterator behavior.

---

## 1. Core Concepts & Exam Rules

### A. Concurrent Collections Overview
* `java.util.concurrent` collections are designed for concurrent access and avoid the coarse locking of `Collections.synchronized...` wrappers.
* Key families:
  * **Concurrent maps/sets:** `ConcurrentHashMap`, `ConcurrentSkipListMap`, `ConcurrentSkipListSet`.
  * **Copy-on-write collections:** `CopyOnWriteArrayList`, `CopyOnWriteArraySet`.
  * **Blocking queues/deques:** `ArrayBlockingQueue`, `LinkedBlockingQueue`, `LinkedBlockingDeque`, `PriorityBlockingQueue`, `SynchronousQueue`, `DelayQueue`.
  * **Non-blocking queues:** `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque`.
* Many concurrent collections provide **weakly consistent iterators**:
  * They do not throw `ConcurrentModificationException`.
  * They may or may not reflect modifications made after iterator creation.
  * They are safe to use concurrently with modification but do not provide a frozen snapshot (except copy-on-write collections).
* Concurrent collections make **individual operations** thread-safe; compound operations (check-then-act across multiple calls) still require atomic methods or external synchronization.
* Legacy synchronized collections (`Vector`, `Hashtable`) and `Collections.synchronized...` wrappers lock at a coarser granularity and have different iteration requirements.

### B. `ConcurrentHashMap`
* Implements `ConcurrentMap` (extends `Map`); does not permit `null` keys or `null` values:
  * `put(null, "x")`, `put("x", null)`, `get(null)` etc. throw `NullPointerException`.
* Common thread-safe atomic methods from `Map`/`ConcurrentMap`:
  * `putIfAbsent(key, value)`
  * `remove(key, value)`
  * `replace(key, oldValue, newValue)`
  * `replace(key, value)`
  * `computeIfAbsent(key, mappingFunction)`
  * `computeIfPresent(key, remappingFunction)`
  * `compute(key, remappingFunction)`
  * `merge(key, value, remappingFunction)`
* Semantics of compute/merge:
  * If a compute/remapping function returns `null`, the key is removed/not inserted.
  * `computeIfAbsent`: if key absent, computes and inserts non-null result.
  * `merge`: if key absent, inserts value (if non-null); if present, applies remapping function; if result `null`, removes key.
  * The mapping/remapping functions should be short and must not attempt recursive updates of the same map (can throw `IllegalStateException` for recursive update).
* `ConcurrentHashMap` does not lock the whole map for reads; `get` is nonblocking. Updates use fine-grained synchronization/CAS.
* `size()` is an estimate during concurrent updates; `mappingCount()` returns a `long` count and is preferred for large maps.
* Iterators over `keySet()`, `values()`, `entrySet()` are weakly consistent and never throw `ConcurrentModificationException`; they are safe alongside concurrent modification.
* Bulk operations:
  * `forEach(parallelismThreshold, action)`
  * `reduce(...)` / `reduceEntries(...)` / `reduceKeys(...)` / `reduceValues(...)`
  * `search(...)` / `searchKeys(...)` / `searchValues(...)`
  * These can run in parallel when map size exceeds the threshold; actions/functions must be thread-safe and side-effect-free or properly coordinated.
* The `keySet`, `values`, and `entrySet` views are backed by the map, so removals through views affect the map; do not rely on view iteration order.

### C. Concurrent Skip-List Collections
* `ConcurrentSkipListMap<K,V>`:
  * Thread-safe sorted map implementing `ConcurrentNavigableMap`/`NavigableMap`.
  * Orders keys by natural ordering or a `Comparator`.
  * Does not permit `null` keys or `null` values (`NullPointerException`).
  * Provides navigational methods (`firstKey`, `lastKey`, `ceilingKey`, `floorKey`, `headMap`, `tailMap`, `subMap`, `descendingMap`, etc.).
  * Iterators are weakly consistent and sorted in ascending key order (unless descending view).
* `ConcurrentSkipListSet<E>`:
  * Thread-safe sorted set implementing `NavigableSet`; backed by `ConcurrentSkipListMap`.
  * Does not permit `null` elements.
  * Ordered natural/comparator; iterators weakly consistent and ascending order.
  * Common operations: `add`, `remove`, `contains`, `ceiling`, `floor`, `higher`, `lower`, `first`, `last`, `headSet`, `tailSet`, `subSet`.
* Skip-list collections trade some update cost for concurrent sorted access without global locking.

### D. Copy-on-Write Collections
* `CopyOnWriteArrayList<E>`:
  * Thread-safe `List`; every mutating operation (`add`, `set`, `remove`, etc.) creates a new copy of the underlying array.
  * Iterators operate on a **snapshot** of the array at iterator creation time; modifications after iterator creation are not visible to that iterator.
  * Iterators do not throw `ConcurrentModificationException`.
  * Iterator `remove`, `set`, and `add` operations throw `UnsupportedOperationException`.
  * Allows `null` elements.
  * Best for read-heavy, rarely modified lists (for example listener lists).
  * `addIfAbsent(E)` is atomic with respect to the list.
* `CopyOnWriteArraySet<E>`:
  * Thread-safe `Set` backed by a `CopyOnWriteArrayList`; no duplicates.
  * Iterators are snapshots and do not support mutation.
  * Allows `null` elements (at most one null, since it is a set).
  * Mutations copy the backing array; suitable for read-mostly sets.
* Copy-on-write collections are not appropriate for write-heavy workloads because each write copies the whole array (O(n)).

### E. Blocking Queues
* `BlockingQueue` extends `Queue` and supports operations that wait for space/items.
* Four groups of methods:
  | Operation | Throws exception | Returns special value | Blocks | Times out |
  | :--- | :--- | :--- | :--- | :--- |
  | Insert | `add(e)` | `offer(e)` | `put(e)` | `offer(e, timeout, unit)` |
  | Remove | `remove()` | `poll()` | `take()` | `poll(timeout, unit)` |
  | Examine | `element()` | `peek()` | — | — |
* Exception/reference behavior:
  * `add` throws `IllegalStateException` if full; `remove`/`element` throw `NoSuchElementException` if empty.
  * `offer` returns `false` if full; `poll`/`peek` return `null` if empty.
  * `put`/`take`/timed `offer`/timed `poll` throw checked `InterruptedException`.
  * Timed `offer`/`poll` return `false`/`null` on timeout.
* None of the standard blocking queues permit `null` elements.
* Implementations:
  * `ArrayBlockingQueue<E>`: bounded, array-backed, FIFO; constructor requires capacity > 0 (`IllegalArgumentException` otherwise); optional fairness.
  * `LinkedBlockingQueue<E>`: optionally bounded (default capacity `Integer.MAX_VALUE`), linked nodes, FIFO; constructors accept an optional capacity but no fairness flag.
  * `LinkedBlockingDeque<E>`: optionally bounded deque; supports `addFirst`, `addLast`, `takeFirst`, `takeLast`, `putFirst`, `putLast`, etc.
  * `PriorityBlockingQueue<E>`: unbounded, priority-ordered (natural/comparator), not FIFO; `take` returns highest-priority element; `null` not allowed; iteration order is not guaranteed to be sorted.
  * `SynchronousQueue<E>`: zero capacity; each put must wait for a matching take (and vice versa); `offer` succeeds only if a consumer is waiting; `peek()` always returns `null`; `isEmpty()` is always `true`; no internal elements.
  * `DelayQueue<E extends Delayed>`: unbounded blocking queue; elements become available only after their delay expires; `take` blocks until an element's delay elapses.
* `BlockingQueue` implementations are thread-safe; producers/consumers can block without busy-waiting.

### F. Non-Blocking Queues
* `ConcurrentLinkedQueue<E>`:
  * Unbounded, thread-safe, FIFO, lock-free/non-blocking.
  * Does **not** implement `BlockingQueue`: no `put`/`take` methods.
  * `offer`, `add`, `poll`, `peek`, `remove`, `element`; `poll`/`peek` return `null` when empty (do not block).
  * Does not permit `null` elements.
  * Iterators are weakly consistent; `size()` is not a constant-time snapshot under concurrent modification and can be expensive because it may traverse changing nodes.
* `ConcurrentLinkedDeque<E>`: concurrent deque version supporting operations at both ends; non-blocking, unbounded, no null.

### G. Synchronized Wrappers (`Collections.synchronized...`)
* Factory methods in `java.util.Collections`:
  * `synchronizedCollection`, `synchronizedList`, `synchronizedSet`, `synchronizedSortedSet`, `synchronizedNavigableSet`.
  * `synchronizedMap`, `synchronizedSortedMap`, `synchronizedNavigableMap`.
* Each individual method of the returned wrapper is synchronized, but iteration and compound operations still need external synchronization on the wrapper:
  ```java
  List<String> list = Collections.synchronizedList(new ArrayList<>());
  synchronized (list) {
      for (String s : list) { ... }
  }
  ```
* Iterators/streams of synchronized wrappers are fail-fast like the backing collection and can throw `ConcurrentModificationException` if not externally synchronized.
* `Collections.unmodifiable...` creates read-only views, not thread-safe wrappers; combining synchronized + unmodifiable can be done as appropriate.
* `Hashtable` and `Vector` are legacy synchronized classes; their iterators are fail-fast and they generally have poorer concurrency than `ConcurrentHashMap`/`CopyOnWriteArrayList`.

### H. Iterators and `ConcurrentModificationException`
* Standard collections (`ArrayList`, `HashMap`, `HashSet`, etc.) use **fail-fast** iterators that may throw `ConcurrentModificationException` if the collection is structurally modified during iteration outside the iterator's own `remove`.
* Concurrent collections use **weakly consistent** iterators (no CME; reflect some/none of concurrent changes).
* Copy-on-write iterators use a **snapshot** (no CME; ignore changes after creation) and reject mutation methods.
* Fail-fast behavior is best-effort, not a guarantee; do not rely on `ConcurrentModificationException` for correctness.
* `Enumeration` from legacy classes is not fail-fast; avoid relying on it for concurrency.

---

### I. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `new ConcurrentHashMap<String,String>().put(null, "v")` | **Runtime Exception** | `NullPointerException`; no null keys. |
| `new ConcurrentHashMap<String,String>().put("k", null)` | **Runtime Exception** | `NullPointerException`; no null values. |
| `new ConcurrentHashMap<String,String>().get(null)` | **Runtime Exception** | `NullPointerException`. |
| `new ConcurrentSkipListMap<String,String>().put("k", null)` | **Runtime Exception** | `NullPointerException`; skip-list map reject null values. |
| `new ConcurrentSkipListSet<String>().add(null)` | **Runtime Exception** | `NullPointerException`. |
| `new PriorityBlockingQueue<String>().add(null)` | **Runtime Exception** | `NullPointerException`; blocking queues reject null. |
| `new ConcurrentLinkedQueue<String>().add(null)` | **Runtime Exception** | `NullPointerException`. |
| `new CopyOnWriteArrayList<String>().add(null)` | **Valid** | Copy-on-write list permits null. |
| `new CopyOnWriteArraySet<String>().add(null)` | **Valid** | Copy-on-write set permits one null. |
| Iterate `HashMap` while another thread structurally modifies it | **Runtime Exception (likely)** | `ConcurrentModificationException` (fail-fast, best-effort). |
| Iterate `ConcurrentHashMap` while it is modified | **Valid** | Weakly consistent iterator; no `ConcurrentModificationException`. |
| `CopyOnWriteArrayList` iterator created, then list `add("x")` | Iterator does not see `"x"` | Iterator holds snapshot from creation; no CME. |
| `CopyOnWriteArrayList.iterator().remove()` | **Runtime Exception** | `UnsupportedOperationException`. |
| `ConcurrentHashMap.computeIfAbsent("k", key -> null)` | **No mapping inserted** | Null computed value means no insertion; later `get("k")` is null. |
| `ConcurrentHashMap.compute("k", (k, v) -> null)` | **Removes key** | Null remapping result deletes mapping. |
| `map.putIfAbsent` versus `if (!containsKey) put` | `putIfAbsent` atomic; check-then-put race | Compound check-then-act is not atomic without atomic method/sync. |
| `new ArrayBlockingQueue<String>(0)` | **Runtime Exception** | `IllegalArgumentException`. |
| `new ArrayBlockingQueue<String>(1).add("a"); add("b")` | Second call **Runtime Exception** | `IllegalStateException` (full). |
| `ArrayBlockingQueue.add` on full queue versus `offer` | `add` throws `IllegalStateException`; `offer` returns `false` | Special-value alternative does not throw for capacity. |
| `ArrayBlockingQueue.poll()` on empty queue | **Valid output:** `null` | Poll returns null when empty. |
| `ArrayBlockingQueue.remove()` on empty queue | **Runtime Exception** | `NoSuchElementException`. |
| `ArrayBlockingQueue.peek()`/`element()` on empty | `peek` returns `null`; `element` throws `NoSuchElementException` | Examine methods differ. |
| `blockingQueue.poll(10, MILLISECONDS)` on empty queue | **Valid output after timeout:** `null` | Returns null on timeout; throws checked `InterruptedException` if interrupted. |
| `blockingQueue.take()` on empty queue | **Blocks** until item available | Throws checked `InterruptedException`. |
| `new SynchronousQueue<String>().offer("x")` with no waiting consumer | **Valid output:** `false` | No capacity; handoff requires waiting taker. |
| `new SynchronousQueue<String>().isEmpty()` | **Valid output:** `true` | SynchronousQueue has no internal capacity/elements. |
| `ConcurrentLinkedQueue<String> q; q.take();` | **Compiler Error** | `ConcurrentLinkedQueue` is not a `BlockingQueue` and has no `take`. |
| `ConcurrentLinkedQueue.poll()` on empty queue | **Valid output:** `null` | Nonblocking. |
| `PriorityBlockingQueue` with elements 5, 1, 3; `take()` | **Valid output:** `1`, `3`, `5` in priority order | Heap ordered; iterator order not guaranteed sorted. |
| `new DelayQueue` with element not yet expired; `take()` | **Blocks until delay expires** | DelayQueue returns only expired elements. |
| Iterate `Collections.synchronizedList` without external sync while another thread modifies | **May throw `ConcurrentModificationException`** | Wrapper methods are synchronized; iterator is not externally locked. |
| Synchronize on wrapper while iterating `Collections.synchronizedList` | **Valid thread-safe iteration** | External `synchronized(list)` blocks wrapper mutations. |

---

## 2. Code Snippets & Edge-Case Examples

### A. `ConcurrentHashMap` Atomic Operations
```java
import java.util.TreeMap;
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentHashMapDemo {
    public static void main(String[] args) {
        ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

        map.putIfAbsent("a", 1);
        map.putIfAbsent("a", 2);
        map.merge("a", 5, Integer::sum);
        map.computeIfAbsent("b", k -> 10);
        map.compute("b", (k, v) -> v + 1);

        System.out.println(new TreeMap<>(map)); // {a=6, b=11}
        System.out.println(map.get("a")); // 6

        try {
            map.put(null, 1);
        } catch (NullPointerException e) {
            System.out.println("no null keys"); // no null keys
        }

        map.compute("b", (k, v) -> null);
        System.out.println(map.containsKey("b")); // false
    }
}
// Output:
// {a=6, b=11}
// 6
// no null keys
// false
```

### B. Weakly Consistent Iteration
```java
import java.util.concurrent.ConcurrentHashMap;

public class WeaklyConsistentDemo {
    public static void main(String[] args) {
        ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
        map.put("one", 1);
        map.put("two", 2);

        int seen = 0;
        for (String key : map.keySet()) {
            seen++;
            if (key.equals("one")) {
                map.put("three", 3); // allowed; no CME
            }
        }
        System.out.println(seen >= 2); // true
        System.out.println(map.containsKey("three")); // true
    }
}
// Output:
// true
// true
// (Iteration order is unspecified; the iterator may or may not observe "three".)
```

### C. `ConcurrentSkipListMap` and `ConcurrentSkipListSet`
```java
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.ConcurrentSkipListSet;

public class SkipListDemo {
    public static void main(String[] args) {
        ConcurrentSkipListMap<Integer, String> map = new ConcurrentSkipListMap<>();
        map.put(3, "three");
        map.put(1, "one");
        map.put(2, "two");
        System.out.println(map); // {1=one, 2=two, 3=three}
        System.out.println(map.ceilingKey(2)); // 2
        System.out.println(map.floorKey(2)); // 2
        System.out.println(map.higherKey(2)); // 3
        System.out.println(map.lowerKey(2)); // 1

        ConcurrentSkipListSet<String> set = new ConcurrentSkipListSet<>();
        set.add("banana");
        set.add("apple");
        set.add("cherry");
        System.out.println(set); // [apple, banana, cherry]
        System.out.println(set.first()); // apple
        System.out.println(set.last()); // cherry
    }
}
// Output:
// {1=one, 2=two, 3=three}
// 2
// 2
// 3
// 1
// [apple, banana, cherry]
// apple
// cherry
```

### D. `CopyOnWriteArrayList` Snapshot Iterator
```java
import java.util.Iterator;
import java.util.concurrent.CopyOnWriteArrayList;

public class CopyOnWriteDemo {
    public static void main(String[] args) {
        CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
        list.add("a");
        list.add("b");

        Iterator<String> iterator = list.iterator();
        list.add("c"); // does not affect existing snapshot iterator

        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
        System.out.println(list); // [a, b, c]

        try {
            iterator.remove();
        } catch (UnsupportedOperationException e) {
            System.out.println("snapshot is read-only"); // snapshot is read-only
        }
    }
}
// Output:
// a
// b
// [a, b, c]
// snapshot is read-only
```

### E. `ArrayBlockingQueue` Methods
```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.TimeUnit;

public class BlockingQueueDemo {
    public static void main(String[] args) throws InterruptedException {
        ArrayBlockingQueue<String> queue = new ArrayBlockingQueue<>(1);
        queue.add("first");
        System.out.println(queue.offer("second")); // false
        try {
            queue.add("third");
        } catch (IllegalStateException e) {
            System.out.println("queue full"); // queue full
        }

        System.out.println(queue.poll()); // first
        System.out.println(queue.poll()); // null
        System.out.println(queue.poll(10, TimeUnit.MILLISECONDS)); // null

        try {
            queue.remove();
        } catch (java.util.NoSuchElementException e) {
            System.out.println("queue empty"); // queue empty
        }
    }
}
// Output:
// false
// queue full
// first
// null
// null
// queue empty
```

### F. `PriorityBlockingQueue` Priority Order
```java
import java.util.concurrent.PriorityBlockingQueue;

public class PriorityQueueDemo {
    public static void main(String[] args) throws InterruptedException {
        PriorityBlockingQueue<Integer> queue = new PriorityBlockingQueue<>();
        queue.add(5);
        queue.add(1);
        queue.add(3);

        System.out.println(queue.take()); // 1
        System.out.println(queue.take()); // 3
        System.out.println(queue.take()); // 5
    }
}
// Output:
// 1
// 3
// 5
```

### G. `SynchronousQueue` Minimal Handoff
```java
import java.util.concurrent.SynchronousQueue;

public class SynchronousQueueDemo {
    public static void main(String[] args) throws InterruptedException {
        SynchronousQueue<String> queue = new SynchronousQueue<>();
        System.out.println(queue.offer("x")); // false (no waiting consumer)
        System.out.println(queue.isEmpty()); // true
        System.out.println(queue.peek()); // null

        Thread producer = new Thread(() -> {
            try {
                queue.put("handoff");
            } catch (InterruptedException ignored) { }
        });
        producer.start();
        System.out.println(queue.take()); // handoff
        producer.join();
    }
}
// Output:
// false
// true
// null
// handoff
```

### H. `ConcurrentLinkedQueue` Is Not Blocking
```java
import java.util.concurrent.ConcurrentLinkedQueue;

public class ConcurrentLinkedQueueDemo {
    public static void main(String[] args) {
        ConcurrentLinkedQueue<String> queue = new ConcurrentLinkedQueue<>();
        queue.offer("a");
        System.out.println(queue.poll()); // a
        System.out.println(queue.poll()); // null

        // queue.take(); // DOES NOT COMPILE: no take() method (not a BlockingQueue)
    }
}
// Output:
// a
// null
```

### I. Synchronized Wrapper Needs External Lock for Iteration
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class SynchronizedListDemo {
    public static void main(String[] args) {
        List<String> list = Collections.synchronizedList(new ArrayList<>());
        list.add("a");
        list.add("b");

        synchronized (list) {
            for (String value : list) {
                System.out.println(value);
            }
        }
    }
}
// Output:
// a
// b
```
