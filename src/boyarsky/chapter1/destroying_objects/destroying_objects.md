# Destroying Objects (OCP Java SE 21 | 1Z0-830)

**Chapter 1: Building Blocks** | Scope: Garbage collection eligibility, reachability, `System.gc()`, finalization, and deterministic resource cleanup.

---

## 1. Core Concepts & Exam Rules

### A. Garbage Collection Fundamentals
* **Garbage collection (GC):** Automatic JVM process that reclaims heap memory used by objects that are no longer reachable.
* **Eligible for GC:** An object with **no live strong references** pointing to it.
* **Not eligible:** An object still reachable through a local variable, instance field, static field, array slot, or collection.
* **Reclaiming is nondeterministic:** The JVM decides **when** (or whether) to run GC. Calling a method or reaching the end of a method does not guarantee immediate collection.
* **References are not objects:** Setting a reference to `null` clears that reference, not the object itself; the object becomes eligible only when **all** references to it are gone.
* **Primitive types:** Not objects and are never garbage collected.

---

### B. How Objects Become Eligible
1. **Reference reassigned:** `Person p = new Person(); p = new Person();` — the first object has no remaining references (assuming none elsewhere).
2. **Reference set to `null`:** `p = null;`
3. **Reference goes out of scope:** A local variable at the end of a method/block no longer keeps its object alive.
4. **Island of isolation:** Two objects reference each other but no external live reference points to either (`a.next = b; b.next = a; a = null; b = null;` → both eligible).
5. **Removed from a collection/array:** Removing the last reference from a `List` or overwriting an array slot can make an object eligible.

---

### C. `System.gc()` and `Runtime.getRuntime().gc()`
* **Suggestion only:** `System.gc()` requests that the JVM run GC; the JVM may ignore or delay it.
* **Not a guarantee:** You cannot force collection or determine exactly when finalizers/cleanup run.
* **Exam trap:** Code that *suggests* GC is not proof an object is destroyed at that exact line.

---

### D. Finalization and Resource Cleanup
* **`finalize()`:** Legacy `Object.finalize()` hook; deprecated and unreliable. It is **not guaranteed** to run, may run at an unpredictable time, and should not be used for resource management.
* **Deterministic cleanup:** Use `try-with-resources` with `AutoCloseable` for files, streams, and other resources that must close promptly.
* **`try`/`finally`:** Alternative when closing manually, with explicit null/closed checks.
* **GC vs. resource closing:** GC handles **memory** (heap objects); it does not substitute for closing OS resources such as file handles or network connections.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Object o = new Object(); o = null;` | **Object eligible for GC (eventually)** | No remaining strong references; collection timing is unspecified. |
| `System.gc();` | **Valid call; collection not guaranteed** | GC request may be ignored by the JVM. |
| Two objects referencing each other with no external references | **Both eligible for GC** | Island of isolation. |
| Object still referenced by a static field | **Not eligible** | Static fields live for the class lifetime and keep objects reachable. |
| Object referenced only by a local variable that goes out of scope | **Eligible after scope exit** | Local reference no longer reachable. |
| Relying on `finalize()` to close a file | **Bad practice / not guaranteed** | Finalization timing/execution is nondeterministic and deprecated. |
| Calling `System.gc()` then assuming `finalize()` ran immediately | **Invalid assumption** | Neither GC nor finalization is guaranteed at that point. |
| `int x = 5;` | **Not garbage collected** | Primitives are values, not heap objects. |
| `try (var reader = Files.newBufferedReader(path)) { ... }` | **Resource deterministically closed** | `AutoCloseable` is closed at the end of `try`, independent of GC. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Clearing the Last Reference
```java
public class EligibilityDemo {
    static class Box {
        String label;
        Box(String label) { this.label = label; }
    }

    public static void main(String[] args) {
        Box box = new Box("first");
        box = null; // first Box is now eligible for GC (no remaining references)
        System.out.println("Reference cleared");
        // Output:
        // Reference cleared
    }
}
```

### B. Island of Isolation
```java
public class IslandDemo {
    static class Node {
        Node next;
    }

    public static void main(String[] args) {
        Node a = new Node();
        Node b = new Node();
        a.next = b;
        b.next = a; // cycle: a <-> b

        a = null;
        b = null;
        // Both nodes are now unreachable from any live root and eligible for GC.
        System.out.println("Island unreachable");
    }
}
```

### C. Deterministic Cleanup with `try-with-resources`
```java
import java.io.BufferedReader;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class ResourceCleanupDemo {
    public static void main(String[] args) throws IOException {
        try (BufferedReader reader = Files.newBufferedReader(Path.of("data.txt"))) {
            System.out.println(reader.readLine());
        } // reader is closed deterministically here, not when GC runs
    }
}
```

### D. Edge Cases and Traps
```java
public class GcTraps {
    private static Object stayAlive = new Object();

    public static void main(String[] args) {
        Object local = new Object();
        local = null;              // eligible for GC
        stayAlive = null;          // now eligible only if no other references exist

        System.gc();               // request only; JVM may choose not to run immediately

        // GC eligibility is not observable directly from Java code.
        // Never rely on finalize() for file/socket/resource cleanup.
    }
}
```
