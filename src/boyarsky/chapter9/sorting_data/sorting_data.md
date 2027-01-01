# Sorting Data (OCP Java SE 21 | 1Z0-830)

**Chapter 9: Collections and Generics** | Scope: `Comparable`, `Comparator`, sorting APIs, comparator factories, and sorting traps.

---

## 1. Core Concepts & Exam Rules

### A. Natural Ordering with `Comparable<T>`
* `Comparable<T>` is in `java.lang` and declares one method: `int compareTo(T other)`.
* A class implements `Comparable<T>` to define its **natural ordering**.
* **Return contract:**
  * Negative integer: this object comes **before** `other`.
  * Zero: this object is **equal in ordering** to `other`.
  * Positive integer: this object comes **after** `other`.
* **Used automatically by:** `Collections.sort(list)`, `list.sort(null)`, `Arrays.sort(objectArray)`, `TreeSet`, and `TreeMap` (unless a `Comparator` is supplied).
* **Consistency with `equals`:** Strongly recommended. If `compareTo` returns `0` for objects that are not `equals`, sorted sets/maps treat them as duplicates.
* **Avoid subtraction:** `return this.value - other.value;` can overflow. Prefer `Integer.compare(this.value, other.value)`.
* **Primitive arrays:** `Arrays.sort(int[])` sorts in ascending natural order; primitive arrays cannot use a `Comparator`.

### B. Custom Ordering with `Comparator<T>`
* `Comparator<T>` is in `java.util` and is a functional interface: `int compare(T first, T second)`.
* A `Comparator` is **external** to the compared type and can be implemented with a lambda or method reference.
* **Return contract:** negative if `first` comes before `second`, zero if equal in ordering, positive if `first` comes after `second`.
* **Comparator factory and default methods:**
  * `Comparator.naturalOrder()` / `Comparator.reverseOrder()`
  * `Comparator.comparing(Function)` / `comparingInt` / `comparingLong` / `comparingDouble`
  * `Comparator.nullsFirst(comparator)` / `Comparator.nullsLast(comparator)`
  * `comparator.reversed()`
  * `comparator.thenComparing(...)` / `thenComparingInt` / `thenComparingLong` / `thenComparingDouble`
* **Key extractors:** `Comparator.comparing` requires the extracted key type to be `Comparable`; otherwise compilation fails.
* **`null` handling:** A comparator that dereferences a `null` key throws `NullPointerException`. Wrap it with `nullsFirst` or `nullsLast` when `null` keys are possible.
* **Contract violations:** A comparator must be consistent, antisymmetric, and transitive. Broken comparators can cause `IllegalArgumentException: Comparison method violates its general contract!` (for example, in TimSort).

### C. Sorting APIs
| API | Mutates Source? | Notes |
| :--- | :---: | :--- |
| `Collections.sort(list)` | Yes | Uses natural ordering; list elements must be mutually `Comparable`. |
| `list.sort(comparator)` | Yes | `null` comparator means natural ordering. |
| `Arrays.sort(array)` | Yes | Object arrays use natural ordering; primitive arrays sort ascending. |
| `Arrays.sort(objectArray, comparator)` | Yes | Comparator overload exists only for object arrays, not primitive arrays. |
| `stream.sorted()` / `stream.sorted(comparator)` | No | Returns a new sorted stream; source collection is unchanged. |
| `TreeSet` / `TreeMap` | Maintained on insert | Elements/keys kept in comparator or natural order. |

* **Stable sorting:** `Collections.sort`, `List.sort`, and `Arrays.sort(Object[])` are stable; equal elements keep their relative order.
* **Immutable collections:** Sorting a `List.of(...)` result or other unmodifiable list throws `UnsupportedOperationException`.
* **`List.sort(null)`:** Uses natural ordering and is valid when elements are `Comparable`.
* **Reverse view vs. comparator:** `Comparator.reversed()` reverses an ordering; `List.reversed()` (Java 21) returns a reversed collection view, not a sorting operation.

---

### D. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Collections.sort(new ArrayList<>(List.of("b", "a")))` | **Valid output:** `[a, b]` | Natural ordering of `String`. |
| `List.of("b", "a").sort(Comparator.naturalOrder());` | **Runtime Exception** | `UnsupportedOperationException` on an immutable list. |
| `List<String> list = new ArrayList<>(List.of("b", "a")); list.sort(null);` | **Valid output:** `[a, b]` | `null` comparator selects natural ordering. |
| `Arrays.sort(new int[] {3, 1, 2});` | **Valid output:** `[1, 2, 3]` | Primitive overload sorts ascending. |
| `Arrays.sort(new int[] {3, 1}, Comparator.reverseOrder());` | **Compiler Error** | No `Comparator` overload for primitive arrays. |
| `Comparator<String> c = (a, b) -> a > b ? 1 : -1;` | **Compiler Error** | Relational `>` is not allowed on reference types. |
| `Comparator<String> c = (a, b) -> a.compareTo(b);` | **Valid** | `compareTo` returns an ordering integer. |
| `list.sort(Comparator.comparing(Person::name).reversed());` | **Valid** | Sorts by name in descending order. |
| `people.sort(Comparator.comparingInt(Person::age).thenComparing(Person::name));` | **Valid** | Primary sort by age, then name for ties. |
| `Comparator.comparing(Person::nonComparableKey);` | **Compiler Error** | Key type does not satisfy `Comparable` bound. |
| `Collections.sort(listOfPlainObjects);` where `Plain` does not implement `Comparable` | **Compiler Error** | `Collections.sort(List<T>)` requires `T extends Comparable<? super T>`. |
| `Arrays.sort(new Object[] {new Object(), new Object()});` | **Runtime Exception** | `ClassCastException`; `Object` is not `Comparable`. |
| Sorting a list containing `null` with `Comparator.naturalOrder()` | **Runtime Exception** | `NullPointerException` while comparing `null`. |
| Sorting a list containing `null` with `Comparator.nullsFirst(Comparator.naturalOrder())` | **Valid** | `null` is placed first. |
| `TreeSet<Person>` using a comparator on a `null` name key | **Runtime Exception** | `NullPointerException` unless comparator is null-safe. |
| `stream.sorted(Comparator.reverseOrder())` on `List.of("a", "b")` | **Valid output stream:** `[b, a]` | Stream sorting returns a new sorted stream; source unchanged. |
| Deliberately inconsistent comparator applied to a large list | **Runtime Exception (possible)** | TimSort may throw `IllegalArgumentException` for contract violation. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Natural Ordering with `Comparable`
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Ticket implements Comparable<Ticket> {
    private final int priority;

    Ticket(int priority) {
        this.priority = priority;
    }

    @Override
    public int compareTo(Ticket other) {
        return Integer.compare(this.priority, other.priority);
    }

    @Override
    public String toString() {
        return "Ticket(" + priority + ")";
    }
}

public class ComparableDemo {
    public static void main(String[] args) {
        List<Ticket> tickets = new ArrayList<>(List.of(
            new Ticket(3), new Ticket(1), new Ticket(2)
        ));
        Collections.sort(tickets);
        System.out.println(tickets);
        // Output:
        // [Ticket(1), Ticket(2), Ticket(3)]
    }
}
```

### B. Comparator Factories and Tie-Breaking
```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

record Person(String name, int age) { }

public class ComparatorDemo {
    public static void main(String[] args) {
        List<Person> people = new ArrayList<>(List.of(
            new Person("Cara", 30),
            new Person("Alice", 25),
            new Person("Bob", 30)
        ));

        people.sort(Comparator.comparingInt(Person::age)
                              .thenComparing(Person::name));

        for (Person person : people) {
            System.out.println(person.name() + " " + person.age());
        }
        // Output:
        // Alice 25
        // Bob 30
        // Cara 30
    }
}
```

### C. Descending Order and Null-Safe Comparison
```java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class ComparatorBoundaryDemo {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Charlie", "Alice", "Bob"));
        names.sort(Comparator.reverseOrder());
        System.out.println(names); // [Charlie, Bob, Alice]

        List<String> withNull = new ArrayList<>(List.of("Bob", null, "Alice"));
        Comparator<String> nullSafe = Comparator.nullsFirst(Comparator.naturalOrder());
        withNull.sort(nullSafe);
        System.out.println(withNull); // [null, Alice, Bob]
    }
}
```

### D. Edge Cases and Compiler/Runtime Traps
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class SortingTraps {
    public static void main(String[] args) {
        // DOES NOT COMPILE: no Comparator overload for primitive arrays
        // Arrays.sort(new int[] {3, 1}, Comparator.reverseOrder());

        // DOES NOT COMPILE: relational operators do not apply to String
        // Comparator<String> bad = (a, b) -> a > b ? 1 : -1;

        // Runtime ClassCastException: Object is not Comparable
        // Arrays.sort(new Object[] {new Object(), new Object()});

        List<String> immutable = List.of("b", "a");
        // immutable.sort(Comparator.naturalOrder()); // UnsupportedOperationException

        List<String> list = new ArrayList<>(List.of("b", "a"));
        list.sort(Comparator.naturalOrder());
        System.out.println(list); // [a, b]

        // Natural ordering on null throws NullPointerException
        // List<String> nulls = new ArrayList<>(List.of("a", null));
        // nulls.sort(Comparator.naturalOrder());
    }
}
```
