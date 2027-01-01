# Introducing Threads (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: `Thread` and `Runnable`, thread creation, lifecycle states, `start`/`run`, `sleep`/`yield`, `join`, interruption, daemon threads, and priorities.

---

## 1. Core Concepts & Exam Rules

### A. Threads and `Runnable`
* A **thread** is an independent path of execution within a JVM process.
* `java.lang.Runnable` is a functional interface:
  ```java
  @FunctionalInterface
  public interface Runnable {
      void run();
  }
  ```
* `java.lang.Thread` implements `Runnable` and represents a thread of execution.
* Ways to define a task:
  * Implement `Runnable` (often with a lambda or method reference) and pass it to `new Thread(runnable)`.
  * Extend `Thread` and override `run()`.
  * Both are valid; implementing `Runnable` separates the task from the thread object and is generally preferred.
* Constructors commonly tested:
  * `new Thread(Runnable r)`
  * `new Thread(Runnable r, String name)`
  * `new Thread(String name)` (subclass overrides `run()`)
  * `new Thread()` (subclass overrides `run()`)
* `Thread` implements `Runnable`, so a `Thread` object can itself be passed to another `Thread` constructor, though this is rarely useful.

### B. `start()` versus `run()`
| Call | Behavior |
| :--- | :--- |
| `thread.start()` | Registers the thread with the scheduler; JVM invokes `run()` in a **new** thread. `start()` returns immediately. |
| `thread.run()` | Ordinary method call in the **current** thread; no new thread is created. |
| Calling `start()` twice on the same `Thread` | Throws unchecked `IllegalThreadStateException`. |
| Calling `start()` after termination | `IllegalThreadStateException` (a thread can only be started once). |
| Calling `run()` directly multiple times | Allowed; it is just a normal method call. |

* A new `Thread` object is in state `NEW` until `start()` is called.
* `start()` does not guarantee which thread runs first or that the new thread runs immediately.
* With a single-threaded executor, tasks run sequentially on that executor's worker thread.

### C. Thread Lifecycle States
`Thread.State` enum values returned by `thread.getState()`:
| State | Meaning |
| :--- | :--- |
| `NEW` | Created but not yet started. |
| `RUNNABLE` | Eligible to run (includes running on CPU and ready in scheduler queue). |
| `BLOCKED` | Waiting to acquire an intrinsic monitor lock (`synchronized`). |
| `WAITING` | Waiting indefinitely for another thread (for example `join()` without timeout, `wait()`, `Condition.await()`, `LockSupport.park()`). |
| `TIMED_WAITING` | Waiting with a timeout (for example `Thread.sleep(ms)`, `join(ms)`, `wait(ms)`, timed `Lock.tryLock`/`Condition.await`). |
| `TERMINATED` | `run()` completed normally or abruptly (exception escaped). |

* A thread is `TERMINATED` after `run()` returns or throws an uncaught exception.
* `Thread.sleep` enters `TIMED_WAITING`; a thread waiting in `join()` enters `WAITING` (or `TIMED_WAITING` with a timeout).
* State transitions are controlled by the JVM/scheduler; tests should not rely on observing transient intermediate states without synchronization.

### D. Common `Thread` Methods
| Method | Behavior |
| :--- | :--- |
| `currentThread()` | Static; returns the currently executing `Thread` object. |
| `getName()` / `setName(String)` | Gets/sets thread name; default names like `Thread-0`; main thread is `"main"`. |
| `getId()` / `threadId()` (Java 19+) | Unique identifier; `threadId()` is the modern accessor (`getId()` deprecated in newer JDKs). |
| `isAlive()` | True after `start()` and before termination (`run()` completed). |
| `join()` | Waits for this thread to terminate; throws checked `InterruptedException`. |
| `join(long millis)` / `join(long millis, int nanos)` | Waits up to the specified time; still throws `InterruptedException`. |
| `Thread.sleep(long millis)` / `sleep(long, int)` | Static; pauses current thread; throws checked `InterruptedException`. |
| `Thread.yield()` | Static hint that current thread is willing to yield the CPU; no guarantee. |
| `interrupt()` | Sets the target thread's interrupt flag; if it is in `sleep`/`wait`/`join`, causes `InterruptedException`. |
| `isInterrupted()` | Instance method; tests the target's interrupt flag without clearing it. |
| `Thread.interrupted()` | Static; tests **current** thread's interrupt flag and clears it. |
| `setDaemon(boolean)` / `isDaemon()` | Marks thread daemon/user; must be set before `start()`. |
| `setPriority(int)` / `getPriority()` | Priority hint from 1 (`MIN_PRIORITY`) to 10 (`MAX_PRIORITY`), default 5 (`NORM_PRIORITY`). |
| `getState()` | Returns current `Thread.State`. |

* `Thread.sleep` does **not** release monitors/locks held by the current thread.
* `join()` releases no monitors held by the joining thread; it is implemented using wait/notify internally.
* `join()` on the current thread with no timeout waits forever (self-deadlock).
* `InterruptedException` is checked; handle or declare it.

### E. Interruption
* `interrupt()` is cooperative: it sets the interrupt status; the target thread decides how to respond.
* If a thread is blocked in `sleep`, `wait`, `join`, or certain interruptible blocking calls, `interrupt()` causes that call to throw `InterruptedException` and the interrupt status is cleared when the exception is thrown.
* If a thread is not blocked, `interrupt()` only sets the flag; `isInterrupted()` returns `true` until cleared.
* `Thread.interrupted()` clears the flag as a side effect:
  ```java
  if (Thread.interrupted()) { ... } // flag now cleared
  ```
* A common pattern after catching `InterruptedException` is to restore the interrupt status (`Thread.currentThread().interrupt()`) and return/clean up.
* Interrupting a thread that has already terminated has no effect on execution.
* `Thread.stop()` is not a safe cancellation mechanism; avoid it.

### F. Daemon Threads
* **User (non-daemon) threads** keep the JVM alive. The JVM exits when all non-daemon threads finish (or `System.exit` is called), terminating daemon threads abruptly.
* **Daemon threads** are background/service threads that do not prevent JVM shutdown.
* Daemon status is inherited from the creating thread; a new thread created by a daemon thread is daemon by default.
* `setDaemon(true)` must be called before `start()`; calling it after start throws `IllegalThreadStateException`.
* `Thread` objects created in `main` default to non-daemon.
* `isDaemon()` reports current status.

### G. Priorities
* Priorities are scheduling hints only; the JVM/OS may ignore them. Never rely on priority for correctness or ordering.
* Valid range: `Thread.MIN_PRIORITY = 1`, `Thread.NORM_PRIORITY = 5`, `Thread.MAX_PRIORITY = 10`.
* `setPriority` outside 1–10 throws `IllegalArgumentException`.
* New threads inherit the priority of the creating thread.
* On some systems priority may affect scheduling; code should be correct at any priority.

---

### H. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `new Thread(() -> System.out.println("worker")).start()` | **Valid output:** `worker` eventually | `run()` executes in the new worker thread. |
| Calling `thread.run()` directly | **Valid output** in current thread | No new thread; runs synchronously on caller. |
| Calling `thread.start()` twice | **Runtime Exception** | `IllegalThreadStateException`. |
| `new Thread().getState()` before `start()` | **Valid output:** `NEW` | Not started yet. |
| `thread.join()` while target is alive | **Blocks** until target terminates | Throws checked `InterruptedException` if interrupted while waiting. |
| `Thread.sleep(100)` | **TIMED_WAITING** while sleeping | Throws checked `InterruptedException` if interrupted. |
| `Thread.sleep(100)` without catch/throws | **Compiler Error** | Unreported checked `InterruptedException`. |
| Interrupt thread blocked in `sleep` | **Runtime checked exception:** `InterruptedException` | Sleep exits early and interrupt status is cleared. |
| Interrupt running thread not in blocking call | **No exception immediately**; flag set | `isInterrupted()` becomes `true`; `Thread.interrupted()` returns/clears it. |
| `Thread.currentThread().interrupt(); Thread.interrupted()` | **Valid output:** `true`; flag cleared | Second `Thread.interrupted()` returns `false`; `isInterrupted()` false afterward. |
| `thread.setDaemon(true)` after `start()` | **Runtime Exception** | `IllegalThreadStateException`. |
| `new Thread(() -> {});` (not started) | **NO thread runs**; state `NEW` | Creating a `Thread` object does not start execution. |
| `thread.setPriority(0)` or `11` | **Runtime Exception** | `IllegalArgumentException`. |
| `Thread.currentThread().getName()` in `main` | **Valid output:** `main` | Main thread name is `main`. |
| Runnable throws uncaught `RuntimeException` | **Thread terminates**; stack trace printed | Exception in one thread does not directly stop other threads. |
| Daemon thread still running when `main` ends | **JVM exits**, daemon terminated | Daemon threads do not keep JVM alive. |
| Non-daemon worker thread still running when `main` ends | **JVM waits** for worker to finish | User threads keep JVM alive. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creating Threads with `Runnable` and `Thread` Subclass
```java
public class ThreadCreationDemo {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> {
            System.out.println("runnable thread: " + Thread.currentThread().getName());
        };
        Thread first = new Thread(task, "worker-1");
        first.start();
        first.join();

        Thread second = new Thread("worker-2") {
            @Override
            public void run() {
                System.out.println("subclass thread: " + Thread.currentThread().getName());
            }
        };
        second.start();
        second.join();
    }
}
// Output:
// runnable thread: worker-1
// subclass thread: worker-2
```

### B. `start()` versus `run()` and Illegal Second Start
```java
public class StartVsRunDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread thread = new Thread(() -> {
            System.out.println("running in: " + Thread.currentThread().getName());
        }, "worker");

        thread.run(); // called directly on main thread
        System.out.println("after run()"); // after run()

        thread.start();
        thread.join();

        try {
            thread.start();
        } catch (IllegalThreadStateException e) {
            System.out.println("cannot start twice"); // cannot start twice
        }
    }
}
// Output:
// running in: main
// after run()
// running in: worker
// cannot start twice
```

### C. Joining and Interrupting a Sleeping Thread
```java
public class InterruptDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread sleeper = new Thread(() -> {
            try {
                Thread.sleep(10_000);
                System.out.println("unreachable");
            } catch (InterruptedException e) {
                System.out.println("interrupted");
                System.out.println(Thread.currentThread().isInterrupted()); // false
            }
        }, "sleeper");

        sleeper.start();
        Thread.sleep(50); // give sleeper time to enter sleep (illustrative timing)
        sleeper.interrupt();
        sleeper.join();
    }
}
// Output:
// interrupted
// false
```

### D. Setting and Checking Interrupt Flag
```java
public class InterruptFlagDemo {
    public static void main(String[] args) {
        Thread.currentThread().interrupt();
        System.out.println(Thread.currentThread().isInterrupted()); // true
        System.out.println(Thread.interrupted()); // true (and clears)
        System.out.println(Thread.currentThread().isInterrupted()); // false
    }
}
// Output:
// true
// true
// false
```

### E. Daemon Thread Does Not Keep JVM Alive
```java
public class DaemonDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread daemon = new Thread(() -> {
            try {
                Thread.sleep(60_000);
            } catch (InterruptedException ignored) { }
            System.out.println("daemon finished");
        });
        daemon.setDaemon(true);
        System.out.println(daemon.isDaemon()); // true
        daemon.start();
        // main ends immediately; daemon is terminated by JVM and never prints
    }
}
// Output:
// true
```

### F. Priority Validation and Settings
```java
public class PriorityDemo {
    public static void main(String[] args) {
        Thread t = new Thread(() -> { });
        System.out.println(t.getPriority()); // 5
        t.setPriority(Thread.MAX_PRIORITY);
        System.out.println(t.getPriority()); // 10
        try {
            t.setPriority(11);
        } catch (IllegalArgumentException e) {
            System.out.println("bad priority"); // bad priority
        }
    }
}
// Output:
// 5
// 10
// bad priority
```

### G. Daemon After Start Trap
```java
public class DaemonAfterStartDemo {
    public static void main(String[] args) {
        Thread t = new Thread(() -> { });
        t.start();
        try {
            t.setDaemon(true);
        } catch (IllegalThreadStateException e) {
            System.out.println("too late"); // too late
        }
    }
}
// Output:
// too late
```
