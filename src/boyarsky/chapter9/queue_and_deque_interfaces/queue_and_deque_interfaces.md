# Using the Queue and Deque Interfaces (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: `Queue` and `Deque` APIs, throw-vs-return methods, `ArrayDeque`, `LinkedList`, priority queues, and traps.

---

## 1. Core Concepts & Exam Rules

### A. `Queue` Interface
A queue is a collection with a **head** (next element to remove) and optional tail/order.

| Purpose | Throws exception on failure | Returns special value on failure |
| :--- | :--- | :--- |
| Insert | `add(e)` | `offer(e)` (`false` if full) |
| Remove head | `remove()` (`NoSuchElementException` if empty) | `poll()` (`null` if empty) |
| Examine head | `element()` (`NoSuchElementException` if empty) | `peek()` (`null` if empty) |

* `PriorityQueue` orders elements by natural ordering or `Comparator` on retrieval; **iteration order is not guaranteed sorted**.
* `PriorityQueue` does not allow `null` elements (`NullPointerException`/throws on add).
* `LinkedList` implements `Queue` (FIFO when used as queue).

### B. `Deque` Interface (Double-Ended Queue)
* Extends `Queue`; supports operations at **both head and tail**.
* **Core methods:**
  * `addFirst(e)` / `offerFirst(e)` / `addLast(e)` / `offerLast(e)`
  * `removeFirst()` / `pollFirst()` / `removeLast()` / `pollLast()`
  * `getFirst()` / `peekFirst()` / `getLast()` / `peekLast()`
  * `push(e)` (head), `pop()` (remove head; throws if empty), `peek()` (head)
* **`ArrayDeque`:** Resizable array-based deque; **does not allow `null` elements**; commonly used for stack/queue.
* **`LinkedList`:** Implements both `List` and `Deque`; allows `null` elements (but nulls complicate deque operations).
* **`Deque` as stack:** Use `push`/`pop`/`peek`; prefer `ArrayDeque` over legacy `Stack`.
* **As queue (FIFO):** Add at tail (`offerLast`/`addLast`), remove from head (`pollFirst`/`removeFirst`).

### C. Common Queue/Deque Implementations
| Implementation | Ordering | Nulls | Notes |
| :--- | :--- | :---: | :--- |
| `ArrayDeque` | Insertion order at ends | No | Fast, resizable deque/stack/queue; no capacity limit. |
| `LinkedList` | Insertion order | Yes | Implements `List` + `Deque`; higher memory overhead. |
| `PriorityQueue` | Priority order (heap) | No | `peek`/`poll` return highest-priority (natural/comparator). |
| `ConcurrentLinkedQueue` | FIFO; weakly consistent | No | Unbounded thread-safe queue. |

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Queue<String> q = new LinkedList<>(); q.offer("a"); q.add("b");` | **Valid** | `offer`/`add` add to tail. |
| `q.poll()` on empty queue | **Valid output:** `null` | `poll` returns null on empty. |
| `q.remove()` or `q.element()` on empty queue | **Runtime Exception** | `NoSuchElementException`. |
| `q.peek()` on empty queue | **Valid output:** `null` | Non-throwing head inspection. |
| `Deque<String> d = new ArrayDeque<>(); d.addFirst("a"); d.addLast("b");` | **Valid** | Head = "a", tail = "b". |
| `new ArrayDeque<String>().add(null);` | **Runtime Exception** | `NullPointerException`; ArrayDeque rejects null. |
| `Deque<String> d = new LinkedList<>(); d.push("a");` | **Valid** | `push` adds to head. |
| `d.pop();` when deque empty | **Runtime Exception** | `NoSuchElementException`. |
| `Deque<String> d = new ArrayDeque<>(); d.peek();` on empty | **Valid output:** `null` | `peek` returns null. |
| `PriorityQueue<Integer> pq = new PriorityQueue<>(); pq.add(30); pq.add(10); pq.add(20);` then `pq.poll()` | **Valid output:** `10` | Natural ordering; smallest retrieved first. |
| `System.out.println(pq);` on `PriorityQueue` after adds | **Output not guaranteed sorted** | Queue only guarantees retrieval order from head, not iteration order. |
| `PriorityQueue.add(null)` | **Runtime Exception** | `NullPointerException` (does not permit null). |
| `Deque<Integer> d = new ArrayDeque<>(List.of(1,2)); d.getFirst();` | **Valid output:** `1` | Constructor accepts `Collection`; getFirst returns head. |
| `Deque<String> d = new ArrayDeque<>(); d.getFirst()` on empty | **Runtime Exception** | `NoSuchElementException`. |
| `Queue<String> q = new ArrayDeque<>();` | **Valid** | ArrayDeque implements Queue. |
| `Deque<String> d = new LinkedList<>(); d.removeFirstOccurrence("a");` | **Valid** | Deque supports occurrence removal methods. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Queue Methods
```java
import java.util.LinkedList;
import java.util.Queue;

public class QueueDemo {
    public static void main(String[] args) {
        Queue<String> queue = new LinkedList<>();
        queue.offer("A");
        queue.offer("B");
        queue.offer("C");

        System.out.println(queue.peek()); // A
        System.out.println(queue.poll()); // A
        System.out.println(queue.remove()); // B
        System.out.println(queue.poll()); // C
        System.out.println(queue.poll()); // null
        System.out.println(queue.peek()); // null
        // queue.remove(); // throws NoSuchElementException if uncommented
    }
}
```

### B. `ArrayDeque` as Stack and Queue
```java
import java.util.ArrayDeque;
import java.util.Deque;

public class DequeDemo {
    public static void main(String[] args) {
        Deque<Integer> deque = new ArrayDeque<>();
        deque.addLast(1);
        deque.addLast(2);
        deque.addFirst(0);
        System.out.println(deque); // [0, 1, 2]

        System.out.println(deque.removeFirst()); // 0
        System.out.println(deque.removeLast());  // 2
        System.out.println(deque); // [1]

        Deque<String> stack = new ArrayDeque<>();
        stack.push("first");
        stack.push("second");
        System.out.println(stack.pop());  // second
        System.out.println(stack.peek()); // first
    }
}
```

### C. PriorityQueue and Traps
```java
import java.util.PriorityQueue;
import java.util.Queue;

public class PriorityQueueDemo {
    public static void main(String[] args) {
        Queue<Integer> pq = new PriorityQueue<>();
        pq.add(30);
        pq.add(10);
        pq.add(20);
        System.out.println(pq.poll()); // 10
        System.out.println(pq.poll()); // 20
        System.out.println(pq.poll()); // 30

        // PriorityQueue with comparator:
        Queue<String> byLength = new PriorityQueue<>(
            (a, b) -> Integer.compare(a.length(), b.length())
        );
        byLength.add("longest");
        byLength.add("a");
        byLength.add("mid");
        System.out.println(byLength.poll()); // a

        // ArrayDeque rejects null:
        // new ArrayDeque<String>().add(null); // NullPointerException
    }
}
```
