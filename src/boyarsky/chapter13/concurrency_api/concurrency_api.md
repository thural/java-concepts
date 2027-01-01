# Concurrency API (OCP Java SE 21 | 1Z0-830)

**Chapter 13: Concurrency** | Scope: `Runnable`/`Callable`, `Future`, `ExecutorService`, `ScheduledExecutorService`, executor factories, pools, lifecycle, `invokeAll`/`invokeAny`, and Java 21 virtual-thread executors.

---

## 1. Core Concepts & Exam Rules

### A. `Runnable` versus `Callable`
| Interface | Method | Return value | Checked exceptions | Functional? |
| :--- | :--- | :--- | :--- | :--- |
| `Runnable` | `void run()` | none | no checked exceptions | yes |
| `Callable<V>` | `V call() throws Exception` | `V` | may throw checked `Exception` | yes |

* `Callable` is in `java.util.concurrent`; `Runnable` is in `java.lang`.
* A `Runnable` lambda that throws a checked exception does not compile; a `Callable` lambda may throw checked exceptions.
* `Executors.callable(Runnable)` wraps a `Runnable` as `Callable<Object>` returning `null`; `Executors.callable(Runnable, T result)` returns the supplied result.
* `Thread` accepts only `Runnable` (or a subclass overriding `run`); to run a `Callable` on a raw `Thread`, wrap it (for example in `FutureTask`) or use an `ExecutorService`.

### B. `Future<V>`
* A `Future` represents the pending result of an asynchronous task.
* Common methods:
  | Method | Behavior |
  | :--- | :--- |
  | `get()` | Waits if necessary, returns result, or throws checked `ExecutionException`/`InterruptedException`. |
  | `get(timeout, unit)` | Waits up to timeout; throws checked `TimeoutException` if not complete. |
  | `isDone()` | True if completed (normally, exceptionally, or cancelled). |
  | `isCancelled()` | True if cancelled before completion. |
  | `cancel(boolean mayInterruptIfRunning)` | Attempts cancellation; may interrupt a running task; returns false if already completed/cannot cancel. |
* If the task throws an exception (checked or unchecked), `Future.get()` throws checked `ExecutionException`; the original failure is `e.getCause()`.
* If the task was cancelled, `Future.get()` throws unchecked `CancellationException`.
* `InterruptedException`, `ExecutionException`, and `TimeoutException` are checked; `CancellationException` and `RejectedExecutionException` are unchecked.
* `get()` on an already completed task returns immediately (or throws the stored exception).
* `isDone()` is true after cancellation as well as normal/exceptional completion.
* `Future.cancel(true)` interrupts a running task; the task may ignore interruption; cancellation does not guarantee the task stops.

### C. `Executor` and `ExecutorService`
* `Executor` has `void execute(Runnable command)`.
* `ExecutorService` extends `Executor` and adds:
  * `submit(...)` — returns a `Future`.
  * `invokeAll(...)`, `invokeAny(...)` — batch execution.
  * `shutdown()`, `shutdownNow()`, `isShutdown()`, `isTerminated()`, `awaitTermination(...)`.
  * Since Java 19, `ExecutorService` extends `AutoCloseable` with default `close()` that performs an orderly shutdown and waits for tasks to finish.
* `submit` overloads:
  * `Future<T> submit(Callable<T> task)`
  * `Future<?> submit(Runnable task)` — `get()` returns `null`
  * `Future<T> submit(Runnable task, T result)` — `get()` returns `result`
* `execute(Runnable)` returns `void`; task exceptions are not captured in a `Future`; they go to the thread's uncaught exception handler (commonly printed to stderr).
* Submitting after shutdown throws unchecked `RejectedExecutionException`.
* `ExecutorService` implementations may reject tasks (for example after shutdown or if queue capacity is exceeded).

### D. Executor Lifecycle and Shutdown
| Method | Behavior |
| :--- | :--- |
| `shutdown()` | Stops accepting new tasks; previously submitted tasks continue to execute. |
| `shutdownNow()` | Stops accepting new tasks, attempts to stop running tasks via interruption, returns a `List<Runnable>` of tasks that never commenced execution. |
| `isShutdown()` | True once `shutdown()` or `shutdownNow()` has been called. |
| `isTerminated()` | True only after shutdown **and** all tasks have completed. |
| `awaitTermination(timeout, unit)` | Blocks until termination or timeout; returns `true` if terminated, `false` on timeout; throws checked `InterruptedException`. Does not itself initiate shutdown. |
| `close()` | Default `AutoCloseable` method: initiates orderly shutdown and waits for completion; useful with try-with-resources. |

* A pool's worker threads are typically **non-daemon**; if you never shut down an executor with live worker threads, the JVM can keep running after `main` ends.
* Always shut down executors in `finally` or use try-with-resources (Java 19+ `ExecutorService` is `AutoCloseable`).
* `submit`/`execute` after `shutdown` throws `RejectedExecutionException`; after `shutdownNow` also rejected.
* Task submitted before shutdown may still complete after `shutdown()`; `isTerminated` remains false until finished.
* `awaitTermination` should be called after requesting shutdown, otherwise the pool stays running and may time out repeatedly.

### E. Executors Factory Methods
| Factory | Returns | Behavior |
| :--- | :--- | :--- |
| `Executors.newSingleThreadExecutor()` | `ExecutorService` | One worker thread; tasks run sequentially in submission order (queued). |
| `Executors.newFixedThreadPool(n)` | `ExecutorService` | Up to `n` reusable worker threads; extra tasks queued. |
| `Executors.newCachedThreadPool()` | `ExecutorService` | Creates threads as needed and reuses idle threads; idle threads expire after 60 seconds; suitable for many short tasks. |
| `Executors.newScheduledThreadPool(n)` | `ScheduledExecutorService` | Pool of `n` threads for delayed/periodic tasks. |
| `Executors.newSingleThreadScheduledExecutor()` | `ScheduledExecutorService` | Single worker thread for delayed/periodic tasks. |
| `Executors.newWorkStealingPool()` | `ExecutorService` | Work-stealing pool (ForkJoinPool based), default parallelism equal to available processors. |
| `Executors.newVirtualThreadPerTaskExecutor()` (Java 21) | `ExecutorService` | Starts a new virtual thread for each task. |

* `Executors` is a utility/factory class; instances are not constructed.
* Fixed/single pools use unbounded queues; `newFixedThreadPool(0)` throws `IllegalArgumentException`.
* `newCachedThreadPool` uses direct handoff (SynchronousQueue-like) and can create many threads under load; no fixed upper bound except OS/thread limits.
* `Executors.newSingleThreadExecutor` wraps so returned service cannot be reconfigured/cast; shutdown disables it.
* `newWorkStealingPool` tasks run concurrently; no ordering guarantee.

### F. `ScheduledExecutorService`
* `ScheduledExecutorService` extends `ExecutorService` and adds:
  * `schedule(Callable<V>, delay, unit)` -> `ScheduledFuture<V>`
  * `schedule(Runnable, delay, unit)` -> `ScheduledFuture<?>`
  * `scheduleAtFixedRate(Runnable, initialDelay, period, unit)`
  * `scheduleWithFixedDelay(Runnable, initialDelay, delay, unit)`
* `ScheduledFuture<V>` extends `Delayed` and `Future<V>`.
* `scheduleAtFixedRate`: starts after initial delay, then attempts to run every `period`; if a run takes longer than period, subsequent runs may start late (they do not execute concurrently with themselves).
* `scheduleWithFixedDelay`: delay measured from completion of one execution to start of the next.
* If a periodic task throws an unchecked exception/error, subsequent executions are suppressed; the exception is available through the returned `ScheduledFuture` (if queried).
* Periodic tasks continue until cancelled (`ScheduledFuture.cancel(...)`) or the executor is shut down.
* Do not call blocking `get()` on a periodic `ScheduledFuture` expecting completion; it never completes normally while periodic.

### G. Batch Methods: `invokeAll` and `invokeAny`
* `invokeAll(Collection<? extends Callable<T>> tasks)`:
  * Blocks until all tasks complete (or are cancelled).
  * Returns `List<Future<T>>` in the **same order** as the input collection.
  * If interrupted while waiting, tasks may be cancelled and `InterruptedException` is thrown.
* `invokeAll(tasks, timeout, unit)`:
  * Waits up to timeout for all; tasks not finished when timeout elapses are cancelled (via interrupt).
  * Returns futures at timeout; `get()` on unfinished/cancelled tasks throws `CancellationException`.
* `invokeAny(tasks)`:
  * Blocks until at least one task completes successfully, returning its result.
  * Cancels remaining tasks.
  * If all tasks fail, throws `ExecutionException` (wrapping one failure).
  * If interrupted, throws `InterruptedException`.
* `invokeAny(tasks, timeout, unit)`:
  * Throws checked `TimeoutException` if no task succeeds before timeout.
  * Cancels remaining tasks.

### H. Java 21 Virtual-Thread Executor
* Java 21 adds `Executors.newVirtualThreadPerTaskExecutor()`:
  ```java
  try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
      Future<Integer> f = executor.submit(() -> 42);
      System.out.println(f.get()); // 42
  }
  ```
* Virtual threads are lightweight threads scheduled by the JVM, not 1:1 with OS threads.
* `Thread.ofVirtual().start(runnable)` starts a virtual thread; `Thread.ofPlatform()` creates platform-thread builders.
* `Thread.currentThread().isVirtual()` reports whether a thread is virtual.
* Regular blocking operations in virtual-thread tasks do not pin an OS thread for the entire blocking period (subject to JDK synchronization restrictions).
* Virtual-thread executors are `AutoCloseable`; `close()` waits for tasks to finish. Virtual threads are daemon threads and do not prevent JVM exit.
* Platform thread pools remain the correct choice for CPU-bound parallelism and resource-limited workloads; virtual threads excel at many concurrent blocking tasks.

---

### I. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Assign lambda that throws checked `IOException` to `Runnable` | **Compiler Error** | `Runnable.run()` cannot throw checked exceptions. |
| Assign same lambda to `Callable<String>` | **Compiles** | `Callable.call()` declares `throws Exception`. |
| `new Thread(() -> throwChecked()).start()` | **Compiler Error** | `Runnable` lambda cannot throw checked exception. |
| `executor.submit(() -> "ok")` | **Returns `Future<String>`** | Resolved to `submit(Callable<T>)`. |
| `executor.submit(() -> System.out.println("x"))` | **Returns `Future<?>`** | Void-compatible lambda resolves to `Runnable` overload. |
| `future.get()` when task returns `"ok"` | **Valid output:** `ok` | Future completed normally. |
| `future.get()` when task throws `IllegalStateException` | **Checked `ExecutionException`** thrown; `getCause()` is `IllegalStateException` | Task exceptions are captured by `Future`. |
| `future.get(100, MILLISECONDS)` when task still running | **Checked `TimeoutException`** | Timeout expires before completion; task continues unless cancelled. |
| `future.get()` without handling checked exceptions | **Compiler Error** | `InterruptedException` and `ExecutionException` must be caught/declared. |
| `future.get()` on cancelled future | **Unchecked `CancellationException`** | Future cancelled before completion. |
| `future.isDone()` after exception or cancellation | **Valid output:** `true` | Completed, failed, and cancelled all count as done. |
| `executor.execute(runnableThatThrows)` then task throws | **Uncaught stack trace**; no `Future` | `execute` does not capture exceptions in a Future. |
| `executor.execute(callable)` | **Compiler Error** | `Executor.execute` accepts only `Runnable`; use `submit(Callable)`. |
| Submit after `executor.shutdown()` | **Runtime Exception** | `RejectedExecutionException`. |
| `shutdown()` called, prior long task still running | `isShutdown()` true, `isTerminated()` false | Terminates after task completes. |
| `awaitTermination(...)` without calling `shutdown()` | **Times out / returns false** (while pool alive) | `awaitTermination` does not initiate shutdown. |
| `shutdownNow()` | **Returns queued `Runnable`s**; attempts to interrupt running tasks | Running tasks may ignore interrupt; never-started tasks returned. |
| `Executors.newFixedThreadPool(2)` without shutdown; `main` returns | **JVM may keep running** | Worker threads are non-daemon; call shutdown or use try-with-resources. |
| `invokeAll(List.of(callable1, callable2))` | **List<Future> same order**; blocks until all done | `get()` each future for results. |
| `invokeAny` with one successful and one failing task | **Valid output:** successful result | Remaining tasks cancelled; all-fail gives `ExecutionException`. |
| `scheduleAtFixedRate` task throws unchecked exception | **Subsequent runs suppressed**; exception stored in `ScheduledFuture` | Periodic execution stops on uncaught exception. |
| Periodic `ScheduledFuture.get()` | **Blocks indefinitely** (task does not complete normally) | Do not call `get()` on periodic futures unless cancelled. |
| `executor.submit(() -> 42).get()` with virtual-thread executor | **Valid output:** `42` | Virtual thread executes callable; `close()` waits for completion. |
| `newVirtualThreadPerTaskExecutor().submit(() -> Thread.currentThread().isVirtual())` | **Valid output:** `true` | Tasks run on virtual threads. |

---

## 2. Code Snippets & Edge-Case Examples

### A. `Callable` and `Future` Result / Exception
```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class CallableFutureDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        try {
            Future<Integer> ok = executor.submit(() -> 6 * 7);
            System.out.println(ok.get()); // 42

            Callable<String> failing = () -> {
                throw new IllegalStateException("boom");
            };
            Future<String> bad = executor.submit(failing);
            try {
                bad.get();
            } catch (ExecutionException e) {
                System.out.println(e.getCause().getClass().getSimpleName()); // IllegalStateException
                System.out.println(e.getCause().getMessage()); // boom
            }
        } finally {
            executor.shutdown();
        }
    }
}
// Output:
// 42
// IllegalStateException
// boom
```

### B. Runnable Submit and Timeout
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.TimeoutException;

public class TimeoutDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        try {
            Future<String> future = executor.submit(() -> {
                Thread.sleep(500);
                return "late";
            });
            try {
                future.get(50, TimeUnit.MILLISECONDS);
            } catch (TimeoutException e) {
                System.out.println("timed out"); // timed out
            }
            System.out.println("done=" + future.isDone()); // done=false
        } finally {
            executor.shutdownNow();
        }
    }
}
// Output:
// timed out
// done=false
```

### C. Lifecycle, Shutdown, and Rejection
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.RejectedExecutionException;
import java.util.concurrent.TimeUnit;

public class ShutdownDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        Future<?> task = executor.submit(() -> System.out.println("task ran"));
        task.get(); // wait for the task before checking lifecycle state
        executor.shutdown();
        System.out.println(executor.isShutdown()); // true
        System.out.println(executor.awaitTermination(1, TimeUnit.SECONDS)); // true
        System.out.println(executor.isTerminated()); // true

        try {
            executor.submit(() -> { });
        } catch (RejectedExecutionException e) {
            System.out.println("rejected"); // rejected
        }
    }
}
// Output:
// task ran
// true
// true
// true
// rejected
```

### D. Try-with-Resources ExecutorService (Java 21)
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class ExecutorCloseDemo {
    public static void main(String[] args) throws Exception {
        int result;
        try (ExecutorService executor = Executors.newFixedThreadPool(2)) {
            Future<Integer> future = executor.submit(() -> 10 + 5);
            result = future.get();
        } // close() shuts down and waits for tasks
        System.out.println(result); // 15
    }
}
// Output:
// 15
```

### E. `invokeAll` and `invokeAny`
```java
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class InvokeDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);
        try {
            List<Callable<String>> tasks = List.of(
                () -> "first",
                () -> "second"
            );
            List<Future<String>> futures = executor.invokeAll(tasks);
            for (Future<String> future : futures) {
                System.out.println(future.get());
            }

            String any = executor.invokeAny(List.of(
                () -> { throw new IllegalStateException("fail"); },
                () -> "success"
            ));
            System.out.println(any);
        } finally {
            executor.shutdown();
        }
    }
}
// Output:
// first
// second
// success
```

### F. Scheduled Executor
```java
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

public class ScheduledDemo {
    public static void main(String[] args) throws InterruptedException {
        ScheduledExecutorService scheduler =
            Executors.newSingleThreadScheduledExecutor();
        try {
            scheduler.schedule(() -> System.out.println("delayed"), 50, TimeUnit.MILLISECONDS);
            scheduler.scheduleAtFixedRate(
                () -> System.out.println("tick"),
                0, 100, TimeUnit.MILLISECONDS
            );
            Thread.sleep(250);
        } finally {
            scheduler.shutdownNow();
        }
    }
}
// Output (sample; number of ticks may vary):
// tick
// delayed
// tick
// tick
```

### G. Periodic Task Exception Stops Future Executions
```java
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;
import java.util.concurrent.TimeUnit;

public class PeriodicFailureDemo {
    public static void main(String[] args) throws Exception {
        ScheduledExecutorService scheduler =
            Executors.newSingleThreadScheduledExecutor();
        ScheduledFuture<?> future = scheduler.scheduleAtFixedRate(() -> {
            System.out.println("run");
            throw new RuntimeException("stop");
        }, 0, 50, TimeUnit.MILLISECONDS);
        Thread.sleep(200);
        System.out.println(future.isDone()); // true
        try {
            future.get();
        } catch (ExecutionException e) {
            System.out.println(e.getCause().getMessage()); // stop
        }
        scheduler.shutdownNow();
    }
}
// Output:
// run
// true
// stop
// (Subsequent periodic executions are suppressed; the exception is captured
// by the ScheduledFuture rather than printed by an uncaught exception handler.)
```

### H. Virtual Thread per Task
```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class VirtualThreadDemo {
    public static void main(String[] args) throws Exception {
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            Future<String> future = executor.submit(() ->
                Thread.currentThread().isVirtual() + ":" + "virtual"
            );
            System.out.println(future.get()); // true:virtual
        }
    }
}
// Output:
// true:virtual
```
