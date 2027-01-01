# Thread-Safe Code (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: `synchronized`, `volatile`, atomic classes, `ReentrantLock`, `ReentrantReadWriteLock`, `Condition`, `Semaphore`, `CountDownLatch`, and `CyclicBarrier`.

---

## 1. Core Concepts & Exam Rules

### A. Thread Safety and Synchronization
* **Thread-safe code** behaves correctly when accessed by multiple threads concurrently, without data corruption or unexpected interleaving.
* **`synchronized`** provides mutual exclusion and visibility:
  * A thread must acquire the monitor (intrinsic lock) of the synchronized object.
  * Only one thread at a time can hold that monitor.
  * Writes made by a thread before releasing the monitor happen-before subsequent reads by a thread that acquires the same monitor.
* Forms:
  * `synchronized` instance method — locks `this`.
  * `synchronized` static method — locks the class object (`MyClass.class`).
  * `synchronized (lock) { ... }` — locks the specified object.
* The monitor is **reentrant**: a thread holding a lock can enter another synchronized block/method on the same lock.
* Synchronization is per-object: two threads synchronizing on different objects do not exclude each other, even if executing the same method.
* `synchronized` blocks automatically release the lock when control exits normally or abruptly (exception).
* Synchronizing on `null` throws `NullPointerException` at runtime.
* Keep synchronized sections short and avoid calling external/blocking code while holding a lock.

### B. `volatile`
* `volatile` fields guarantee **visibility** and ordering: writes are visible to subsequent reads by other threads; the compiler/JVM cannot cache the value in a way that hides updates.
* `volatile` does **not** make compound operations atomic:
  ```java
  volatile int count = 0;
  count++; // read-modify-write, not atomic
  ```
* Use `volatile` for flags/state where only single reads/writes occur (for example `volatile boolean running`), or for safely publishing an immutable object reference.
* `volatile` is only for fields; local variables cannot be `volatile`.
* `final` fields have safe initialization semantics under certain conditions; immutable objects are naturally thread-safe when safely published.

### C. Atomic Classes
* `java.util.concurrent.atomic` classes provide lock-free, thread-safe operations via compare-and-set (CAS):
  * `AtomicInteger`, `AtomicLong`, `AtomicBoolean`
  * `AtomicReference<V>`
  * `AtomicIntegerArray`, `AtomicLongArray`, `AtomicReferenceArray<E>`
  * `LongAdder`, `DoubleAdder` (high-contention additive counters; `sum()`)
* `AtomicInteger` methods:
  * `get()`, `set(int)`, `lazySet(int)`
  * `incrementAndGet()`, `getAndIncrement()`, `decrementAndGet()`, `getAndDecrement()`
  * `addAndGet(int)`, `getAndAdd(int)`
  * `compareAndSet(expected, update)` -> `boolean`
  * `getAndSet(int)`
  * `updateAndGet(IntUnaryOperator)`, `accumulateAndGet(int, IntBinaryOperator)`
* Each atomic method is atomic, so `atomic.incrementAndGet()` is safe across threads; `int++` is not.
* Multiple atomic calls are not automatically atomic together; use `compareAndSet` loops or `updateAndGet`/`accumulateAndGet` when a compound update must be atomic.
* `AtomicReference.compareAndSet(expected, update)` compares references using reference identity (`==`), not `equals`; many atomic classes also provide `weakCompareAndSet` variants.
* Atomic classes guarantee visibility of their values (volatile-like semantics).

### D. Lock Framework
* `java.util.concurrent.locks.Lock`:
  | Method | Behavior |
  | :--- | :--- |
  | `lock()` | Acquires lock, blocking if necessary; not interruptible (except implementations may). |
  | `lockInterruptibly()` | Acquires unless interrupted; throws checked `InterruptedException`. |
  | `tryLock()` | Nonblocking acquisition; returns `true` if acquired, `false` otherwise. |
  | `tryLock(timeout, unit)` | Waits up to timeout; returns boolean; throws checked `InterruptedException`. |
  | `unlock()` | Releases lock; generally must be called by owner in `finally`. |
  | `newCondition()` | Creates a `Condition` bound to this lock. |
* `ReentrantLock` is the main `Lock` implementation:
  * Reentrant (hold count increments on repeated `lock()` by same thread).
  * `new ReentrantLock()` unfair by default; `new ReentrantLock(true)` requests fairness.
  * `getHoldCount()`, `isHeldByCurrentThread()`, `isLocked()`, `isFair()`, `hasQueuedThreads()`.
  * Calling `unlock()` when the current thread does not hold the lock throws unchecked `IllegalMonitorStateException`.
  * Unlike `synchronized`, `lock()` does not automatically release; always `unlock()` in `finally`.
* `ReentrantReadWriteLock`:
  * Provides `readLock()` and `writeLock()`.
  * Multiple threads may hold the read lock concurrently when no writer holds the write lock.
  * The write lock is exclusive: no readers or other writers while held.
  * A thread holding a read lock cannot upgrade to the write lock; attempting to do so deadlocks. A writer can downgrade by acquiring the read lock before releasing the write lock.
  * Locks are reentrant and support fairness constructors; `getReadLockCount()`, `getWriteHoldCount()`, `isWriteLockedByCurrentThread()`.
* `Lock` vs `synchronized`:
  * `Lock` supports `tryLock`, interruptible acquisition, optional fairness, and multiple condition queues.
  * `synchronized` is simpler, automatically releases on exit, and cannot time out/attempt acquisition.

### E. `Condition`
* Obtain with `lock.newCondition()`; use only while holding that lock.
* `await()` releases the lock, waits, and reacquires the lock before returning; throws checked `InterruptedException`.
* `await(timeout, unit)` returns `boolean` (`false` if timed out); `awaitNanos`, `awaitUninterruptibly`, `signal()`, `signalAll()`.
* `signal` wakes one waiting thread; `signalAll` wakes all; the awakened thread must reacquire the lock.
* Calling `await`/`signal` without holding the associated lock throws unchecked `IllegalMonitorStateException`.
* Always wait in a `while` loop checking the predicate to handle spurious wakeups and missed conditions.

### F. Coordination Utilities
| Utility | Purpose / key methods |
| :--- | :--- |
| `Semaphore` | Controls access to a pool of permits. `acquire()`, `acquire(n)`, `tryAcquire()`, `release()`, `availablePermits()`, `drainPermits()`. Blocking acquire throws `InterruptedException`. No thread ownership for permits. |
| `CountDownLatch` | One-shot gate: threads call `await()` until count reaches zero via `countDown()`. `await(timeout, unit)` returns boolean; `getCount()`. Count cannot be reset or increased. |
| `CyclicBarrier` | Reusable barrier: `parties` threads call `await()`; when all arrive, optional barrier action runs and all proceed. Throws `BrokenBarrierException`/`TimeoutException` on failure; `reset()` breaks current waiters. |
| `Exchanger<V>` | Threads pair up and swap objects at `exchange(...)`. (Advanced/less common on the exam.) |

* `Semaphore` initializes with a permit count; `release()` increases permits (even beyond initial count); `acquire()` blocks when no permits remain. Fairness optional.
* `CountDownLatch` count is set in constructor; negative count throws `IllegalArgumentException`; `countDown()` at zero has no effect; await returns immediately once zero.
* `CyclicBarrier` parties must be > 0; barrier action runs by the last thread to arrive before threads are released; barrier automatically resets for reuse after release.
* `CyclicBarrier.await(timeout, unit)` throws `TimeoutException` if not all arrive in time, `InterruptedException` if interrupted, `BrokenBarrierException` if barrier breaks. A broken barrier remains broken until `reset()`; reset causes waiting threads to get `BrokenBarrierException`.
* `CountDownLatch` and `Semaphore` are not reusable/reset in the same way as `CyclicBarrier`; `CountDownLatch` is one-shot.

---

### G. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Two threads update shared `int` with `count++` | **Race condition** (wrong final count possible) | Read-modify-write is not atomic. |
| Two threads increment shared `AtomicInteger` with `incrementAndGet()` | **Valid output:** correct total after joins | Each atomic update is thread-safe. |
| `volatile int n; n++` from multiple threads | **Race condition** | `volatile` gives visibility, not atomicity. |
| `synchronized` instance methods on same object called by two threads | **Mutual exclusion** | Both lock `this`. |
| One thread in `synchronized` instance method, another in `synchronized` static method of same class | **No mutual exclusion** | Instance method locks object; static method locks `Class` object. |
| `synchronized` block on two different lock objects | **No mutual exclusion** | Locks are per-object. |
| Reentrant `lock.lock(); lock.lock();` then unlock once | **Still held**; hold count 1 | Reentrant lock hold count decremented once. |
| `lock.unlock()` on a lock not held by current thread | **Runtime Exception** | `IllegalMonitorStateException`. |
| `lock.lock()` without `unlock()` in `finally` | **Lock leak/deadlock risk** | Explicit locks do not auto-release. |
| `tryLock()` when held by another thread | **Valid output:** `false` | Nonblocking failure; no exception. |
| `tryLock(100, MILLISECONDS)` interrupted | **Checked `InterruptedException`** | Timed interruptible acquisition. |
| `lockInterruptibly()` interrupted while waiting | **Checked `InterruptedException`** | Interruptible lock acquisition. |
| Read locks held by multiple readers | **Valid concurrent access** | Readers share read lock. |
| Read lock held while current thread tries `writeLock().lock()` | **Deadlock** | Read-to-write upgrade not allowed. |
| `condition.await()` without holding associated lock | **Runtime Exception** | `IllegalMonitorStateException`. |
| `condition.await()` interrupted | **Checked `InterruptedException`**; lock reacquired | Must handle/declare. |
| `condition.signal()` without holding lock | **Runtime Exception** | `IllegalMonitorStateException`. |
| `new CountDownLatch(-1)` | **Runtime Exception** | `IllegalArgumentException`. |
| `CountDownLatch.await()` when count is 0 | **Returns immediately** | Gate already open. |
| `CountDownLatch` await with timeout before count reaches 0 | **Valid output:** `false` | Timed await returns false; no exception. |
| `CyclicBarrier.await()` when one party times out | **Other waiters get `BrokenBarrierException`**; timed waiter gets `TimeoutException` | Barrier becomes broken. |
| `CyclicBarrier.await()` after successful cycle | **Reusable**; available for next cycle | Auto-resets after tripping. |
| `Semaphore(1).acquire()` twice without release | **Second acquire blocks** | No permits remain; and deadlocks if same thread cannot release before acquire. |
| `Semaphore.release()` before any acquire | **Permits increase** | Semaphore has no permit ownership. |
| `Semaphore.tryAcquire()` when no permits | **Valid output:** `false` | Nonblocking failure. |
| `new Semaphore(-1)` | **Runtime Exception** | `IllegalArgumentException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Synchronized Counter
```java
public class SynchronizedCounterDemo {
    static int count = 0;

    static synchronized void increment() {
        count++;
    }

    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                increment();
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println(count); // 2000
    }
}
// Output:
// 2000
```

### B. `volatile` Flag and Atomic Counter
```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicCounterDemo {
    static volatile boolean running = true;
    static final AtomicInteger counter = new AtomicInteger();

    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> {
            while (running) {
                counter.incrementAndGet();
            }
        };

        Thread worker = new Thread(task);
        worker.start();
        while (counter.get() == 0) {
            Thread.onSpinWait(); // wait until worker has incremented at least once
        }
        running = false; // volatile ensures worker observes the change
        worker.join();

        System.out.println(counter.get() > 0); // true
    }
}
// Output:
// true
```

### C. `ReentrantLock` Reentrancy and `tryLock`
```java
import java.util.concurrent.locks.ReentrantLock;

public class ReentrantLockDemo {
    public static void main(String[] args) {
        ReentrantLock lock = new ReentrantLock();

        lock.lock();
        try {
            System.out.println(lock.isHeldByCurrentThread()); // true
            System.out.println(lock.getHoldCount()); // 1

            lock.lock(); // reentrant
            try {
                System.out.println(lock.getHoldCount()); // 2
                System.out.println(lock.tryLock()); // true (already held, reentrant)
                lock.unlock(); // matches tryLock
            } finally {
                lock.unlock(); // matches second lock()
            }
            System.out.println(lock.getHoldCount()); // 1
        } finally {
            lock.unlock(); // matches first lock()
        }
        System.out.println(lock.isHeldByCurrentThread()); // false
    }
}
// Output:
// true
// 1
// 2
// true
// 1
// false
```

### D. `ReentrantLock` Blocks Other Threads and `tryLock` Fails
```java
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

public class TryLockDemo {
    public static void main(String[] args) throws InterruptedException {
        ReentrantLock lock = new ReentrantLock();
        CountDownLatch acquired = new CountDownLatch(1);

        Thread holder = new Thread(() -> {
            lock.lock();
            try {
                acquired.countDown();
                Thread.sleep(200);
            } catch (InterruptedException ignored) { }
            finally {
                lock.unlock();
            }
        });
        holder.start();
        acquired.await(); // holder now owns the lock

        System.out.println(lock.tryLock(10, TimeUnit.MILLISECONDS)); // false
        holder.join();
        System.out.println(lock.tryLock()); // true
        lock.unlock();
    }
}
// Output:
// false
// true
```

### E. `Condition` Wait/Signal
```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class ConditionDemo {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition ready = lock.newCondition();
    private boolean available = false;

    void produce() {
        lock.lock();
        try {
            available = true;
            ready.signal();
        } finally {
            lock.unlock();
        }
    }

    void consume() throws InterruptedException {
        lock.lock();
        try {
            while (!available) {
                ready.await();
            }
            System.out.println("consumed");
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        ConditionDemo demo = new ConditionDemo();
        Thread consumer = new Thread(() -> {
            try {
                demo.consume();
            } catch (InterruptedException ignored) { }
        });
        consumer.start();
        Thread.sleep(50);
        demo.produce();
        consumer.join();
    }
}
// Output:
// consumed
```

### F. `ReentrantReadWriteLock` Shared Read / Exclusive Write
```java
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class ReadWriteLockDemo {
    public static void main(String[] args) throws InterruptedException {
        ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
        rw.readLock().lock();
        try {
            System.out.println(rw.getReadLockCount()); // 1
            // Another reader could acquire readLock concurrently.
        } finally {
            rw.readLock().unlock();
        }

        rw.writeLock().lock();
        try {
            System.out.println(rw.isWriteLockedByCurrentThread()); // true
        } finally {
            rw.writeLock().unlock();
        }
    }
}
// Output:
// 1
// true
```

### G. `CountDownLatch`
```java
import java.util.concurrent.CountDownLatch;

public class CountDownLatchDemo {
    public static void main(String[] args) throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(2);

        Thread t1 = new Thread(() -> {
            System.out.println("t1");
            latch.countDown();
        });
        Thread t2 = new Thread(() -> {
            System.out.println("t2");
            latch.countDown();
        });
        t1.start();
        t2.start();
        latch.await();
        System.out.println("released count=" + latch.getCount()); // released count=0
    }
}
// Output (order of t1/t2 may vary):
// t1
// t2
// released count=0
```

### H. `CyclicBarrier` and Reuse
```java
import java.util.concurrent.CyclicBarrier;

public class CyclicBarrierDemo {
    public static void main(String[] args) throws Exception {
        CyclicBarrier barrier = new CyclicBarrier(2,
            () -> System.out.println("barrier action"));

        Runnable task = () -> {
            try {
                barrier.await();
                System.out.println("passed");
                barrier.await(); // second cycle
                System.out.println("passed again");
            } catch (Exception e) {
                throw new RuntimeException(e);
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();
    }
}
// Output (passed lines may interleave in either order):
// barrier action
// passed
// passed
// barrier action
// passed again
// passed again
```

### I. `Semaphore`
```java
import java.util.concurrent.Semaphore;

public class SemaphoreDemo {
    public static void main(String[] args) throws InterruptedException {
        Semaphore semaphore = new Semaphore(1);
        semaphore.acquire();
        System.out.println(semaphore.availablePermits()); // 0
        System.out.println(semaphore.tryAcquire()); // false
        semaphore.release();
        System.out.println(semaphore.availablePermits()); // 1
        System.out.println(semaphore.tryAcquire()); // true
        semaphore.release();
    }
}
// Output:
// 0
// false
// 1
// true
```
