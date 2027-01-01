# Serializing Data (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: `Serializable`, `transient` and `static`, `serialVersionUID`, `ObjectOutputStream`/`ObjectInputStream`, deserialization constructors, `Externalizable`, custom hooks, and serialization exceptions.

---

## 1. Core Concepts & Exam Rules

### A. Applying the `Serializable` Interface
* **Serialization** converts an object graph into a byte stream; **deserialization** reconstructs objects from that stream.
* `java.io.Serializable` is a **marker interface**: it declares no methods. A class becomes serializable by implementing it (directly or through a superclass).
* If a class implements `Serializable`, all its subclasses are serializable automatically, even if subclasses do not explicitly write `implements Serializable`.
* Serialization requires every object reachable through non-transient, non-static instance fields to be serializable:
  * Primitives (`int`, `double`, `boolean`, etc.) are serializable.
  * References may be `null`.
  * Referenced objects' **runtime classes** must implement `Serializable` (or `Externalizable`); an interface/abstract type is fine if the actual object is serializable.
  * Arrays are serializable if their component type is serializable; `Object[]` containing a nonserializable element fails.
* If any object in the graph is not serializable, `ObjectOutputStream.writeObject` throws checked `NotSerializableException` (a subclass of `IOException`).
* Common serializable JDK types include `String`, wrapper classes, `BigDecimal`/`BigInteger`, `Date`, and most standard collections (`ArrayList`, `HashMap`, etc.) when their contained elements are serializable.
* An object does not need a no-arg constructor to be serialized if it is `Serializable`; deserialization works differently (see section D).
* You can serialize an object to a byte array or file and later deserialize it in a different JVM as long as the class definition is available and compatible.

### B. Marking Data `transient` and Handling `static`
* `transient` applied to an instance field excludes that field from default serialization:
  ```java
  private transient String password;
  ```
* On deserialization, a `transient` field receives its **default value**: `null` for references, `0`/`0.0` for numeric primitives, `false` for `boolean`, `'\u0000'` for `char`.
* `static` fields are **not** serialized because they belong to the class, not to an individual object. After deserialization, static fields have their current class values in the receiving JVM.
* `transient` and `static` fields are skipped by default serialization even if their types are not serializable.
* `transient` cannot be combined meaningfully with `final` for serialization: a transient final field still receives its default value on deserialization and cannot easily be reassigned. Avoid transient final fields for serialized data.
* A `transient` field can be recomputed/restored in a custom `readObject` method if needed.
* Declaring a field `transient` only affects Java serialization; it does not prevent other serialization libraries/APIs from handling the field.
* `serialPersistentFields` can explicitly define the serializable fields of a class (advanced, rarely tested), overriding default field discovery.

### C. Ensuring That a Class Is Serializable
* Check the entire reachable object graph:
  * A field declared as `Object`, an interface, or an abstract class is serializable only if the actual referenced object's class is serializable.
  * Collections/maps require their elements/keys/values to be serializable to serialize successfully.
  * A nonserializable field causes `NotSerializableException` when `writeObject` reaches it.
* **Nonserializable superclass rule:**
  * If a serializable class extends a **nonserializable** superclass, the superclass fields are **not** serialized.
  * During deserialization, the first nonserializable superclass's **no-arg constructor** is invoked to initialize the superclass portion.
  * If that superclass has no accessible no-arg constructor, deserialization fails with checked `InvalidClassException`.
  * Constructors of serializable classes (including the class being deserialized) are **not** invoked during normal deserialization.
* If a superclass is serializable, all subclass fields are serialized normally and no superclass constructor runs during deserialization.
* **`serialVersionUID`:**
  ```java
  private static final long serialVersionUID = 1L;
  ```
  * Recommended in every serializable class to control version compatibility.
  * If omitted, the JVM computes a default UID from the class signature/members, which can change when the class changes.
  * During deserialization, if the stream's UID differs from the local class's UID, `ObjectInputStream.readObject` throws checked `InvalidClassException`.
  * Even with the same UID, incompatible structural changes can cause failures or missing/defaulted fields; a matching UID is necessary but not a full compatibility guarantee.
  * `serialVersionUID` must be `static final long`; declaring it as an instance field or another primitive type does not make it the version UID (and may trigger a compiler warning or a computed UID).
* Serialization is not secure for untrusted input: deserializing arbitrary bytes can create unexpected object graphs and trigger code. Use validation/filtering if data is untrusted.

### D. Storing Data with `ObjectOutputStream` and `ObjectInputStream`
* `ObjectOutputStream` writes objects and class metadata to an `OutputStream`:
  ```java
  try (ObjectOutputStream out =
           new ObjectOutputStream(Files.newOutputStream(path))) {
      out.writeObject(account);
  }
  ```
  * Constructor declares checked `IOException`.
  * `writeObject(Object obj)` declares checked `IOException`; writes the object graph and metadata.
  * `writeInt`, `writeUTF`, `writeBoolean`, etc. write primitives; they must be read with matching `read...` methods in the same order.
  * Multiple `writeObject` calls can write multiple objects in sequence to the same stream.
  * `flush()`/`close()` flush buffered data; try-with-resources closes automatically.
  * `writeObject(null)` writes a null reference; `readObject()` returns `null`.
* `ObjectInputStream` reads the byte stream created by `ObjectOutputStream`:
  ```java
  try (ObjectInputStream in =
           new ObjectInputStream(Files.newInputStream(path))) {
      Account account = (Account) in.readObject();
  }
  ```
  * Constructor declares checked `IOException` and reads/validates the stream header.
  * `readObject()` returns `Object` and declares checked `ClassNotFoundException` and `IOException`.
  * Objects must be read in the same order/format they were written; primitive fields must match their write/read calls.
  * Cast the returned object; an incompatible cast throws unchecked `ClassCastException`.
  * `EOFException` (checked, `IOException`) is thrown when attempting to read beyond the end (or if stream is empty when reading the header).
  * `StreamCorruptedException` (checked, `IOException`) is thrown for an invalid/corrupt stream header.
  * `OptionalDataException` (checked, `IOException`) can occur if primitive/object reads do not match the stream contents.
* Serialization preserves object graph identity within a single stream: writing the same object twice references the same serialized handle, and deserialization returns the same instance for both references (not two independent copies).
* Serialized classes are resolved by name when deserialized; if the class is not on the classpath, `ClassNotFoundException` is thrown.
* Serialization can also be done in memory with `ByteArrayOutputStream` and `ByteArrayInputStream`; these are useful for tests and embedded data but have the same rules/exceptions.

### E. Understanding the Deserialization Creation Process
* For a normal `Serializable` class:
  1. `ObjectInputStream` allocates the object without calling any serializable class constructor.
  2. The first nonserializable superclass's no-arg constructor runs (if one exists).
  3. Non-static, non-transient fields are restored from the stream.
  4. `transient` fields stay at default values (unless restored in a custom `readObject`).
  5. `static` fields are not restored; they come from the loaded class.
  6. `readObject` (if defined) is invoked, and `readResolve` (if defined) can replace the returned object.
* Because serializable constructors do not run, field initializers and constructor validation/invariants are skipped. A class can use `readObject` to validate state or re-establish invariants.
* Custom serialization hooks (exact signatures; usually `private`):
  ```java
  private void writeObject(ObjectOutputStream out) throws IOException {
      out.defaultWriteObject(); // writes default fields
      // write extra data
  }

  private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
      in.defaultReadObject(); // reads default fields
      // read extra data / restore transient fields
  }
  ```
  * If `defaultWriteObject()`/`defaultReadObject()` is omitted, default fields are not automatically written/read.
  * Hook signatures must match exactly; otherwise default serialization is used and the method is not called.
* `private Object writeReplace() throws ObjectStreamException` can substitute another object before serialization.
* `private Object readResolve() throws ObjectStreamException` can return a replacement object after deserialization; commonly used for singletons (`ObjectStreamException` is an `IOException` subclass).
* **`Externalizable`:**
  * `java.io.Externalizable` extends `Serializable` and declares:
    ```java
    void writeExternal(ObjectOutput out) throws IOException;
    void readExternal(ObjectInput in) throws IOException, ClassNotFoundException;
    ```
  * The class is responsible for writing/reading all state itself.
  * A class implementing `Externalizable` must be `public` and provide a **public no-arg constructor**; `ObjectInputStream` calls that constructor before `readExternal`, so it throws `InvalidClassException` if absent/inaccessible.
  * Unlike normal `Serializable`, the public no-arg constructor runs during deserialization, and then `readExternal` populates fields.
* `Enum` types are serialized by name and deserialize to the same enum constant; `readResolve` is not needed for enums.
* Records implementing `Serializable` serialize their components and are reconstructed using record semantics; do not assume normal constructor-skipping behavior for records.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Class implements `java.io.Serializable` with only primitives/String fields | **Valid** | Default serialization succeeds. |
| Class does not implement `Serializable`; `writeObject(new Plain())` | **Runtime Exception** | Checked `NotSerializableException` (subclass of `IOException`). |
| Serializable class has a field of nonserializable type, populated | **Runtime Exception** | Checked `NotSerializableException` when writing the graph. |
| Serializable class has a `null` field of nonserializable type | **Valid** | `null` reference is serialized without serializing a field value. |
| Serializable class has a `transient` nonserializable field | **Valid** | `transient` field is skipped by default serialization. |
| `transient String password = "secret";` serialized then deserialized | **Valid output:** `password == null` | Transient fields reset to default (`null`). |
| `transient int count = 7;` deserialized | **Valid output:** `0` | Transient primitive gets default value. |
| `static int count = 1;` changed to `2`, then object deserialized | **Valid output:** static field remains `2` (current class value) | Static fields are not serialized. |
| `serialVersionUID` absent, class changes, old stream deserialized | **Runtime Exception** if computed UID changes | Checked `InvalidClassException`; matching UIDs are required for compatibility. |
| Explicit `serialVersionUID` differs between write and read classes | **Runtime Exception** | Checked `InvalidClassException: local class incompatible: stream classdesc serialVersionUID = ...`. |
| `serialVersionUID` declared as `private static final long serialVersionUID = 1L;` | **Valid** | Correct conventional declaration for version UID. |
| Serializable class extends nonserializable superclass with accessible no-arg ctor | **Valid** | Superclass no-arg constructor runs on deserialization; superclass fields are reinitialized. |
| Serializable class extends nonserializable superclass with no accessible no-arg ctor | **Runtime Exception** | Checked `InvalidClassException` during deserialization. |
| Serializable subclass constructor | **Not called on deserialization** | Object allocated without running Serializable class constructors. |
| `ObjectOutputStream.writeObject(obj)` without catch/throws | **Compiler Error** | `IOException` is checked. |
| `ObjectInputStream.readObject()` without catch/throws | **Compiler Error** | Checked `IOException` and `ClassNotFoundException` must be handled/declared. |
| Deserializing a class not on the classpath | **Runtime Exception** | Checked `ClassNotFoundException`. |
| Constructing `ObjectInputStream` on an empty stream | **Runtime Exception** | Checked `EOFException` while reading the stream header. |
| `readObject()` on corrupted/non-serialized bytes | **Runtime Exception** | Checked `StreamCorruptedException` (invalid stream header). |
| Reading more objects than were written | **Runtime Exception** | Checked `EOFException`. |
| Casting deserialized object to wrong type | **Runtime Exception** | Unchecked `ClassCastException`. |
| `writeObject(null)` then `readObject()` | **Valid output:** `null` | Null reference round-trips. |
| Writing same object reference twice in one stream then reading | **Valid output:** two references to same instance | Serialization preserves graph identity/handles. |
| Serializing an `Externalizable` class with no public no-arg constructor | **Runtime Exception at deserialization** | Checked `InvalidClassException`; public no-arg ctor required. |
| `Externalizable` deserialization | **Public no-arg constructor runs**, then `readExternal` | Unlike normal `Serializable`, constructor executes. |
| Custom `private void readObject(...)` with wrong signature (for example `public`) | **Method not invoked as hook** | Default serialization behavior applies; exact signature required. |
| `writeObject` on object with transient fields, then custom `readObject` restores them | **Valid output:** restored values | Custom hook can recompute/read transient data. |
| `ObjectOutputStream` wrapping a stream that fails to flush/close | **May lose data or throw `IOException`** | Must flush/close; try-with-resources recommended. |
| Record implementing `Serializable` with serializable components | **Valid** | Record serialization restores component state via record semantics. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Basic Serialization and Deserialization
```java
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
import java.nio.file.Files;
import java.nio.file.Path;

public class BasicSerializationDemo {
    static class User implements Serializable {
        private static final long serialVersionUID = 1L;

        String name;
        int age;
        transient String password;
        static int version = 1;

        User(String name, int age, String password) {
            this.name = name;
            this.age = age;
            this.password = password;
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        Path dir = Files.createTempDirectory("serialize-demo");
        Path file = dir.resolve("user.bin");
        try {
            User original = new User("Ada", 36, "secret");
            try (ObjectOutputStream out =
                     new ObjectOutputStream(Files.newOutputStream(file))) {
                out.writeObject(original);
            }

            User.version = 99; // static change is not stored in the stream

            User restored;
            try (ObjectInputStream in =
                     new ObjectInputStream(Files.newInputStream(file))) {
                restored = (User) in.readObject();
            }

            System.out.println(restored.name); // Ada
            System.out.println(restored.age); // 36
            System.out.println(restored.password); // null (transient)
            System.out.println(User.version); // 99 (current static value)
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// Ada
// 36
// null
// 99
```

### B. `NotSerializableException` from a Nonserializable Field
```java
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.NotSerializableException;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class NotSerializableDemo {
    static class Plain {
        int value = 1;
    }

    static class Holder implements Serializable {
        private static final long serialVersionUID = 1L;
        Plain plain = new Plain();
    }

    public static void main(String[] args) {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Holder());
        } catch (NotSerializableException e) {
            System.out.println("not serializable"); // not serializable
        } catch (IOException e) {
            System.out.println("other io problem");
        }
    }
}
// Output:
// not serializable
```

### C. Nonserializable Superclass Constructor During Deserialization
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class SuperclassSerializationDemo {
    static class Parent {
        Parent() {
            System.out.println("parent constructor"); // runs on deserialization
        }
    }

    static class Child extends Parent implements Serializable {
        private static final long serialVersionUID = 1L;
        String value;

        Child(String value) {
            System.out.println("child constructor"); // runs only when created normally
            this.value = value;
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Child("data"));
        }

        System.out.println("-- deserializing --");
        try (ObjectInputStream in =
                 new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Child copy = (Child) in.readObject();
            System.out.println(copy.value);
        }
    }
}
// Output:
// parent constructor
// child constructor
// -- deserializing --
// parent constructor
// data
```

### D. `Externalizable`
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.Externalizable;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectInputStream;
import java.io.ObjectOutput;
import java.io.ObjectOutputStream;

public class ExternalizableDemo {
    public static class Point implements Externalizable {
        private int x;
        private int y;

        public Point() {
            System.out.println("no-arg constructor"); // required by Externalizable
        }

        Point(int x, int y) {
            this.x = x;
            this.y = y;
        }

        @Override
        public void writeExternal(ObjectOutput out) throws IOException {
            out.writeInt(x);
            out.writeInt(y);
        }

        @Override
        public void readExternal(ObjectInput in) throws IOException {
            x = in.readInt();
            y = in.readInt();
        }

        @Override
        public String toString() {
            return "(" + x + "," + y + ")";
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Point(3, 4));
        }

        try (ObjectInputStream in =
                 new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Point p = (Point) in.readObject();
            System.out.println(p); // (3,4)
        }
    }
}
// Output:
// no-arg constructor
// (3,4)
```

### E. Custom `writeObject` / `readObject` Hooks
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class CustomHooksDemo {
    static class Secret implements Serializable {
        private static final long serialVersionUID = 1L;
        private String value;
        private transient int length;

        Secret(String value) {
            this.value = value;
            this.length = value.length();
        }

        private void writeObject(ObjectOutputStream out) throws IOException {
            out.defaultWriteObject(); // writes value
            out.writeInt(length);     // explicitly stores transient length
        }

        private void readObject(ObjectInputStream in)
                throws IOException, ClassNotFoundException {
            in.defaultReadObject();   // restores value
            length = in.readInt();    // restores transient length
        }
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Secret("hello"));
        }

        try (ObjectInputStream in =
                 new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Secret copy = (Secret) in.readObject();
            System.out.println(copy.value); // hello
            System.out.println(copy.length); // 5
        }
    }
}
// Output:
// hello
// 5
```

### F. Empty/Invalid Stream Traps
```java
import java.io.EOFException;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.StreamCorruptedException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CorruptStreamDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("corrupt-stream-demo");
        Path empty = dir.resolve("empty.bin");
        Path junk = dir.resolve("junk.bin");
        try {
            Files.write(empty, new byte[0]);
            Files.writeString(junk, "not a serialization stream");

            try (ObjectInputStream in =
                     new ObjectInputStream(Files.newInputStream(empty))) {
                in.readObject();
            } catch (EOFException e) {
                System.out.println("empty stream"); // empty stream
            } catch (ClassNotFoundException e) {
                System.out.println("missing class");
            }

            try (ObjectInputStream in =
                     new ObjectInputStream(Files.newInputStream(junk))) {
                in.readObject();
            } catch (StreamCorruptedException e) {
                System.out.println("bad header"); // bad header
            } catch (ClassNotFoundException e) {
                System.out.println("missing class");
            }
        } finally {
            Files.deleteIfExists(empty);
            Files.deleteIfExists(junk);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// empty stream
// bad header
```
