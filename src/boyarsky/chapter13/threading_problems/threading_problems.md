# Threading Problems (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: race conditions, data races and visibility, deadlock, livelock, starvation, happens-before, and `wait`/`notify`/`notifyAll`.

---

## 1. Core Concepts & Exam Rules

### A. Race Conditions
* A **race condition** occurs when correctness depends on the relative timing/interleaving of threads.
* Common patterns:
  * **Check-then-act:** check a condition, then act based on it; another thread can change state in between.
  * **Read-modify-write:** read a value, compute a new value, write it back; increments (`count++`) are not atomic.
  * **Put-if-absent:** check absence then put; two threads can both decide to insert.
* Solutions:
  * Synchronize the whole invariant (same lock for all accesses).
  * Use atomic classes (`AtomicInteger`, `compareAndSet`, `updateAndGet`).
  * Use concurrent collections' atomic methods (`putIfAbsent`, `computeIfAbsent`, `merge`).
  * Prefer immutable objects and thread confinement where possible.
* Synchronizing only one access path is insufficient: all threads that read/write shared mutable state must use the same synchronization strategy.

### B. Data Races and Visibility
* A **data race** occurs when two threads access the same variable concurrently, at least one access is a write, and the accesses are not ordered by happens-before synchronization.
* Without synchronization, the JVM/CPU may cache values in registers/CPU caches or reorder instructions, so one thread may not observe another thread's writes.
* **`volatile`** provides visibility and ordering for that field but does **not** make compound actions atomic:
  ```java
  volatile int count = 0;
  count++; // still a race: read, add, write are separate
  ```
* **`synchronized`** guarantees mutual exclusion and visibility: unlock happens-before a subsequent lock of the same monitor.
* **Atomic classes** provide visibility and atomic individual operations.
* **Happens-before relationships** include:
  * Thread start: actions before `thread.start()` happen-before actions in the started thread.
  * Thread join: actions in a thread happen-before `join()` returns in another thread.
  * Monitor: unlock of a monitor happens-before a later lock of the same monitor.
  * `volatile`: write to a volatile field happens-before a later read of that field.
  * `final` fields and safe publication rules.
  * Concurrent collection operations and executor task submission/completion establish appropriate ordering for their own data structures.
* Race conditions can exist even without a formal data race (for example two atomic operations whose combination must be atomic).

### C. Deadlock
* **Deadlock:** two or more threads wait forever for locks/resources held by each other; no thread can proceed.
* Classic lock-order deadlock:
  * Thread 1 acquires lock A, then waits for lock B.
  * Thread 2 acquires lock B, then waits for lock A.
* Deadlock can involve more than two locks in a cycle, or wait/notify conditions where no thread can satisfy another's condition.
* Detection:
  * Thread dumps / `jstack` show blocked threads and lock ownership.
  * `java.lang.management.ThreadMXBean.findDeadlockedThreads()` can identify deadlocked threads programmatically.
* Prevention:
  * Acquire multiple locks in a consistent global order.
  * Avoid nested locks where possible; minimize lock scope.
  * Use `tryLock` with timeout/backoff (for example `ReentrantLock.tryLock(100, MILLISECONDS)`), releasing held locks and retrying if acquisition fails.
  * Do not call external code/callbacks while holding locks.
* `synchronized` has no timeout/try-lock; `ReentrantLock` can break potential deadlocks with `tryLock` or timed acquisition.

### D. Livelock and Starvation
* **Livelock:** threads are not blocked/waiting, but they repeatedly change state/retry in response to each other without making progress (for example two threads repeatedly backing off in lockstep).
  * Common in optimistic retry loops that keep colliding.
  * Mitigation: randomized backoff, central coordination, fair scheduling/resource allocation, bounded retries, or simpler locking.
* **Starvation:** one or more threads are unable to acquire resources/CPU/locks because other threads monopolize them; progress occurs overall, but not for the starved thread.
  * Causes: unfair locks, high-priority threads dominating, long-held locks, continuous stream of higher-priority work.
  * Mitigation: fair `ReentrantLock(true)`/`Semaphore(true)`, avoid relying on thread priorities, minimize lock hold times.
* Compare:
  * Deadlock: no involved thread makes progress; circular waiting.
  * Livelock: threads keep doing work/responding but overall no progress.
  * Starvation: some threads make progress; a specific thread (or group) does not get resources.
* `Thread.yield()` and thread priorities are only hints; neither guarantees fairness/progress.

### E. `wait()`, `notify()`, and `notifyAll()`
* `wait()`, `wait(long)`, `wait(long, int)`, `notify()`, and `notifyAll()` are `final` methods on `Object`.
* Rules:
  * A thread must own the object's monitor to call `wait`/`notify`/`notifyAll`; otherwise unchecked `IllegalMonitorStateException` is thrown at runtime.
  * `wait()` releases the monitor and waits; when it returns it owns the monitor again.
  * `wait()` throws checked `InterruptedException` if interrupted while waiting.
  * `wait(timeout)` may return due to timeout, notification, interruption, or spurious wakeup.
  * `notify()` wakes one arbitrary waiting thread on that monitor; the awakened thread must reacquire the monitor before continuing.
  * `notifyAll()` wakes all waiting threads on that monitor; each competes to reacquire the lock.
  * `notify`/`notifyAll` do not release the monitor themselves; the current thread releases it when exiting the synchronized block/method.
* Always wait in a `while` loop checking the condition:
  ```java
  synchronized (lock) {
      while (!condition) {
          lock.wait();
      }
      // condition is true while holding lock
  }
  ```
  The loop handles spurious wakeups, lost notifications, and condition changes by other threads.
* Notification is not stored: calling `notify` with no waiters has no effect. A waiter checks the shared condition before waiting; state changes + wait inside the same monitor avoid lost wakeups.
* Prefer `notifyAll()` unless you can prove `notify()` is safe; with multiple waiters/conditions, `notify()` can wake a thread that cannot proceed and leave the right waiter sleeping.
* `wait`/`notify` vs `Condition`: `Condition.await`/`signal`/`signalAll` have analogous semantics with `ReentrantLock`; wait/signal must be called while holding the associated lock.

### F. `wait()` versus `sleep()`
| Feature | `Object.wait()` | `Thread.sleep()` |
| :--- | :--- | :--- |
| Class | Instance method on `Object` | Static method on `Thread` |
| Monitor requirement | Must own object monitor (`synchronized`) | No monitor required |
| Releases lock? | **Yes**, releases the monitor while waiting | **No**, does not release locks |
| Wakes on | `notify`/`notifyAll`, timeout, interrupt, spurious | Timeout or interrupt |
| Checked exception | `InterruptedException` | `InterruptedException` |
| Typical use | Coordinate shared state/conditions | Delay/pause current thread |

* `Thread.sleep` cannot be notified; `Object.wait` can.
* `Thread.yield` is a scheduler hint and releases no locks.
* Calling `wait`/`notify` on a `Thread` object is legal syntax only while synchronized on that thread object, but usually a poor design.

### G. Interruption and Cancellation Problems
* Interruption is cooperative; a thread must check/handle `InterruptedException` or its interrupt flag.
* Catching `InterruptedException` and swallowing it can leave cancellation broken; restore status with `Thread.currentThread().interrupt()` if appropriate.
* Busy-wait loops can consume CPU and cause starvation; prefer blocking/wait mechanisms.
* Never use `Thread.stop()` for cancellation.

---

### H. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Object lock = new Object(); lock.wait();` in a method that declares `throws InterruptedException` | **Runtime Exception** | `IllegalMonitorStateException` (current thread does not own monitor). |
| Same `lock.wait()` without catch/throws | **Compiler Error** | Unreported checked `InterruptedException` (in addition to monitor issue). |
| `lock.notify()` without `synchronized (lock)` | **Runtime Exception** | `IllegalMonitorStateException`. |
| `synchronized (lock) { lock.wait(); }` and another thread calls `notify` | **Valid wait/wakeup** | Waiter releases lock; after notify it reacquires lock before returning. |
| `wait()` returns while condition still false (spurious wakeup or another thread consumed) | **Possible** | Always re-check predicate in a `while` loop. |
| `notify()` called before `wait()` with no shared state change | **Notification lost** | `notify` has no effect without waiters; waiter may wait until timeout/forever. |
| `notify()` with multiple different-condition waiters | May wake wrong thread | Use separate locks/conditions or `notifyAll` plus predicate loops. |
| `Thread.sleep` inside synchronized block | **Lock remains held** | Other threads cannot enter the synchronized monitor. |
| `lock.wait()` inside synchronized block | **Lock released while waiting** | Other threads can acquire monitor and change condition. |
| Two threads lock A then B and B then A | **Deadlock possible** | Circular lock wait; use ordering or `tryLock` timeout. |
| `ReentrantLock.tryLock(100, MILLISECONDS)` on contended lock | **Returns false** if timeout | Can break deadlock cycles by backing off/releasing held locks. |
| Thread doing repeated retries in response to another thread without progress | **Livelock** | Threads active but no useful progress; add backoff/coordination. |
| Low-priority/unlucky thread never acquires unfair lock | **Starvation** | Overall progress continues; use fair lock/semaphore or reduce contention. |
| Shared `volatile int count`; multiple threads do `count++` | **Race condition** | Volatile visibility does not make read-modify-write atomic. |
| Shared `int count` unsynchronized; one thread writes, another reads | **Data race/visibility problem** | No happens-before; reader may see stale/unspecified value. |
| `count++` protected by same `synchronized` monitor in all threads | **Thread-safe** | Mutual exclusion + happens-before. |
| Thread `start()` then actions in new thread | **Happens-before** | Thread start establishes ordering. |
| Another thread's `join()` returns | **Happens-before** | Actions in terminated thread happen-before return from join. |
| `Thread.currentThread().interrupt()` then sleep | **Checked `InterruptedException`** | Sleep exits early and clears flag. |
| `Thread.stop()` used for cancellation | **Unsafe/not recommended** | Can leave objects inconsistent; use interruption/cooperative cancellation. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Check-Then-Act Race and Atomic Fix
```java
import java.util.concurrent.atomic.AtomicInteger;

public class RaceFixDemo {
    private int unsafeCount = 0;
    private final AtomicInteger safeCount = new AtomicInteger();

    synchronized void incrementUnsafeSafely() {
        unsafeCount++;
    }

    void incrementAtomic() {
        safeCount.incrementAndGet();
    }

    public static void main(String[] args) throws InterruptedException {
        RaceFixDemo demo = new RaceFixDemo();
        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                demo.incrementUnsafeSafely();
                demo.incrementAtomic();
            }
        };
        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println(demo.unsafeCount); // 2000
        System.out.println(demo.safeCount.get()); // 2000
    }
}
// Output:
// 2000
// 2000
```

### B. `wait`/`notifyAll` Producer-Consumer
```java
import java.util.LinkedList;
import java.util.Queue;
import java.util.concurrent.CountDownLatch;

public class WaitNotifyDemo {
    private final CountDownLatch waiting = new CountDownLatch(1);
    private final Queue<Integer> queue = new LinkedList<>();
    private final int capacity = 1;

    synchronized void put(int value) throws InterruptedException {
        while (queue.size() == capacity) {
            wait();
        }
        queue.add(value);
        System.out.println("produced " + value);
        notifyAll();
    }

    void awaitWaiting() throws InterruptedException {
        // Coordinates the demo so the producer runs after the consumer waits.
        waiting.await();
    }

    synchronized int take() throws InterruptedException {
        while (queue.isEmpty()) {
            wait();
        }
        int value = queue.remove();
        System.out.println("consumed " + value);
        notifyAll();
        return value;
    }

    public static void main(String[] args) throws InterruptedException {
        WaitNotifyDemo buffer = new WaitNotifyDemo();
        Thread consumer = new Thread(() -> {
            try {
                buffer.waiting.countDown();
                buffer.take();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        consumer.start();
        buffer.awaitWaiting();
        buffer.put(1);
        consumer.join();
    }
}
// Output:
// produced 1
// consumed 1
```

### C. `wait` Without Ownership Trap
```java
public class IllegalWaitDemo {
    public static void main(String[] args) throws InterruptedException {
        Object lock = new Object();
        try {
            lock.wait(); // not inside synchronized (lock)
        } catch (IllegalMonitorStateException e) {
            System.out.println("must own monitor"); // must own monitor
        }
    }
}
// Output:
// must own monitor
```

### D. `sleep` Holds Lock While `wait` Releases It
```java
public class SleepHoldsLockDemo {
    private static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread holder = new Thread(() -> {
            synchronized (lock) {
                try {
                    Thread.sleep(200);
                } catch (InterruptedException ignored) { }
            }
        });
        holder.start();
        Thread.sleep(50);

        long start = System.nanoTime();
        synchronized (lock) {
            // must wait for holder's sleep/lock to finish
        }
        long elapsedMillis = (System.nanoTime() - start) / 1_000_000;
        System.out.println(elapsedMillis >= 100); // true
    }
}
// Output:
// true
```

### E. Deadlock-Prone Lock Order versus Timed `tryLock`
```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class DeadlockAvoidanceDemo {
    private final ReentrantLock first = new ReentrantLock();
    private final ReentrantLock second = new ReentrantLock();

    boolean transfer() throws InterruptedException {
        if (first.tryLock(100, TimeUnit.MILLISECONDS)) {
            try {
                if (second.tryLock(100, TimeUnit.MILLISECONDS)) {
                    try {
                        System.out.println("locked both"); // locked both
                        return true;
                    } finally {
                        second.unlock();
                    }
                }
            } finally {
                first.unlock();
            }
        }
        return false; // release first lock before returning if second not acquired
    }

    public static void main(String[] args) throws InterruptedException {
        System.out.println(new DeadlockAvoidanceDemo().transfer()); // true
    }
}
// Output:
// locked both
// true
```

### F. Happens-Before with `join`
```java
public class JoinVisibilityDemo {
    private static String result;

    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            result = "ready"; // write before thread terminates
        });
        worker.start();
        worker.join(); // actions before join returns happen-before main reads
        System.out.println(result); // ready
    }
}
// Output:
// ready
```

### G. Livelock / Starvation Illustrations
```java
/*
Livelock (conceptual):
Two workers repeatedly detect a collision and both politely back off,
then retry in lockstep, forever making no progress:
while (collision) {
    releaseResource();
    Thread.yield();
    retry();
}
// Add randomized backoff/central coordination or a queue to ensure progress.

Starvation (conceptual):
An unfair lock is held/reacquired continuously by high-priority or
long-running threads; a low-priority thread waits indefinitely for its turn.
Use ReentrantLock(true) / Semaphore(permits, true), reduce hold times,
and do not rely on thread priorities for fairness.
*/
```
