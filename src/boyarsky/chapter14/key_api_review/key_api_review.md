# Review of Key APIs (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: consolidated review of `Path`, `Files`, NIO.2 attributes/traversal, byte and character streams, file reading/writing, serialization, `Console`, and high-yield exam traps.

---

## 1. Core Concepts & Exam Rules

### A. File System and `Path` API

#### Factories and Conversion
| API | Result / Behavior |
| :--- | :--- |
| `FileSystems.getDefault()` | Default platform `FileSystem`. |
| `Path.of(String first, String... more)` | Creates a `Path` (Java 11+); no file-system access. |
| `Paths.get(String first, String... more)` | Classic `Path` factory; no file-system access. |
| `Path.of(URI)` / `Paths.get(URI)` | `Path` from a `file:` URI. |
| `file.toPath()` / `path.toFile()` | Convert between `java.io.File` and `Path`. |
| `path.toUri()` | Converts to a `file:` `URI`. |
| `path.toAbsolutePath()` | Resolves relative path against working directory; does not normalize/check existence. |
| `path.toRealPath(LinkOption...)` | Existing canonical absolute path; resolves symlinks unless `NOFOLLOW_LINKS`; throws checked `IOException`. |

#### Path Manipulation
| Method | Key Rule |
| :--- | :--- |
| `getFileName()` | Final name; `null` for root. |
| `getParent()` | Path without final element; `null` for root/single name. |
| `getRoot()` | Root component or `null` for relative path. |
| `getNameCount()` / `getName(int)` | Name elements only (root excluded); zero-based; out-of-range throws `IllegalArgumentException`. |
| `subpath(begin, end)` | End exclusive; bounds validated. |
| `normalize()` | Removes `.` and lexical `..`; no file-system/symlink resolution. |
| `resolve(Path/String)` | Absolute argument replaces `this`; relative joins without normalizing. |
| `resolveSibling(Path/String)` | Resolves against `getParent()`; absolute returns argument. |
| `relativize(Path)` | Relative path from `this` to other; both absolute or both relative; otherwise `IllegalArgumentException`. |
| `startsWith` / `endsWith` | Compare name elements; `endsWith("/b")` does **not** match `/a/b`. |
| `equals` / `compareTo` | Syntactic path equality/ordering; no file-system identity or normalization. |
| `Files.isSameFile(p1, p2)` | Actual file identity (follows links); checked `IOException`. |
| `Files.mismatch(p1, p2)` | `-1L` if identical; otherwise zero-based first differing byte offset; checked `IOException`. |
| `toFile()` | Not supported for non-default file-system providers (throws `UnsupportedOperationException`). |
| `InvalidPathException` | Unchecked (`IllegalArgumentException`); invalid path syntax. |

#### `File` Legacy Review
| Method | Behavior |
| :--- | :--- |
| `new File(path)` | Path reference; target need not exist. |
| `exists`, `isDirectory`, `isFile`, `canRead`, `canWrite`, `canExecute` | Boolean checks. |
| `isHidden()` | Declares checked `IOException`. |
| `length()` | File size or `0` on failure; no exception. |
| `lastModified()` | Millis timestamp or `0`; no exception. |
| `mkdir()` / `mkdirs()` | Create one/all directories; return boolean. |
| `createNewFile()` | Atomically creates empty file; returns false if exists; declares `IOException`. |
| `delete()` | Deletes file/empty directory; returns boolean, no exception for missing. |
| `renameTo(File)` | Platform-dependent move/rename; returns boolean. |
| `getCanonicalPath()` / `getCanonicalFile()` | Resolve `.`/`..`/symlinks; declare checked `IOException`. |
| `list()` / `listFiles()` | Direct children; return `null` if not a directory/error. |

### B. `Files` API Review

#### Checks and Attributes
| API | Key Rule |
| :--- | :--- |
| `exists`, `notExists` | Boolean; false/false possible if access cannot be determined. |
| `isDirectory`, `isRegularFile` | Follow links unless `LinkOption.NOFOLLOW_LINKS`. |
| `isSymbolicLink` | Tests the link itself. |
| `isReadable`, `isWritable`, `isExecutable`, `isHidden` | Current access checks; `isHidden` throws checked `IOException`. |
| `size(Path)` | `long` bytes; checked `IOException`. |
| `getLastModifiedTime` / `setLastModifiedTime` | `FileTime`; checked `IOException`. |
| `readAttributes(Path, BasicFileAttributes.class, LinkOption...)` | Reads basic snapshot; NOFOLLOW for link itself. |
| `readAttributes(Path, "basic:*")` | Map of basic attributes. |
| `getAttribute` / `setAttribute` | Generic attribute access (`"basic:size"`, `"size"`). |
| `getPosixFilePermissions` / `setPosixFilePermissions` | POSIX-only; unsupported throws `UnsupportedOperationException`. |

#### Creation, Copy, Move, Delete
| API | Key Rule |
| :--- | :--- |
| `createFile(Path, FileAttribute...)` | Empty file; parent must exist; existing path -> `FileAlreadyExistsException`. |
| `createDirectory(Path, FileAttribute...)` | One directory; parent must exist; existing -> `FileAlreadyExistsException`. |
| `createDirectories(Path, FileAttribute...)` | Creates missing parents; existing directory is okay; existing file -> `FileAlreadyExistsException`. |
| `createTempFile(...)` / `createTempDirectory(...)` | Creates temp file/directory; returns `Path`. |
| `createSymbolicLink(link, target)` | Link can target nonexistent path; parent must exist. |
| `createLink(link, existing)` | Hard link; same file store. |
| `copy(source, target, CopyOption...)` | Target existing -> `FileAlreadyExistsException` unless `REPLACE_EXISTING`; directories copied shallowly. |
| `copy(InputStream, Path, CopyOption...)` | Returns bytes copied; does not close input stream. |
| `copy(Path, OutputStream)` | Returns bytes copied; does not close output stream. |
| `move(source, target, CopyOption...)` | Target existing -> `FileAlreadyExistsException` unless `REPLACE_EXISTING`; `ATOMIC_MOVE` may throw `AtomicMoveNotSupportedException`. |
| `delete(Path)` | Missing -> `NoSuchFileException`; non-empty dir -> `DirectoryNotEmptyException`; symlink deleted itself. |
| `deleteIfExists(Path)` | `false` if missing; `true` if deleted; still throws on non-empty dir. |
| `isSameFile` / `mismatch` | File identity / content comparison. |
| `list(Path)` | Lazy direct children `Stream<Path>`; close it. |
| `newDirectoryStream(Path, glob...)` | Direct children `DirectoryStream`; close it; glob matches file names. |
| `walk(Path, maxDepth, FileVisitOption...)` | Lazy depth-first `Stream<Path>` including start; close; `FOLLOW_LINKS` optional; terminal I/O errors become `UncheckedIOException`. |
| `find(Path, maxDepth, BiPredicate<Path,BasicFileAttributes>, FileVisitOption...)` | Lazy matching paths including start if matched; close; same depth/link rules. |
| `walkFileTree(Path, FileVisitor)` / `fileTree(Path, Set, maxDepth, FileVisitor)` | Visitor traversal; checked `IOException`; `SimpleFileVisitor` default rethrows failures. |

#### Reading/Writing Files
| API | Key Rule |
| :--- | :--- |
| `readAllBytes` | Entire file as `byte[]`. |
| `readString(Path[, Charset])` | Entire file as `String`; default UTF-8. |
| `readAllLines(Path[, Charset])` | All lines as `List<String>`; terminators stripped; default UTF-8. |
| `write(Path, byte[], OpenOption...)` | Writes bytes; default create/truncate/write. |
| `write(Path, Iterable<CharSequence>, [Charset,] OpenOption...)` | Writes each line + platform line separator; default UTF-8. |
| `writeString(Path, CharSequence, [Charset,] OpenOption...)` | Writes exact characters; no added newline; default UTF-8. |
| `lines(Path[, Charset])` | Lazy `Stream<String>`; close it; default UTF-8. |
| `newBufferedReader(Path[, Charset])` | Buffered character reader; default UTF-8. |
| `newBufferedWriter(Path, [Charset,] OpenOption...)` | Buffered character writer; default UTF-8/create/truncate/write. |
| `newInputStream` / `newOutputStream` | Byte streams; checked `IOException`. |
| `COPY_ATTRIBUTES` / `NOFOLLOW_LINKS` | Copy/attribute option behavior. |
| `APPEND` / `TRUNCATE_EXISTING` / `CREATE_NEW` | Cannot combine `APPEND` and `TRUNCATE_EXISTING`; `CREATE_NEW` fails if exists. |

### C. I/O Streams Review

#### Hierarchy and Naming
| Direction | Byte Base | Character Base |
| :--- | :--- | :--- |
| Input | `InputStream` | `Reader` |
| Output | `OutputStream` | `Writer` |

* `*Stream` classes are byte streams; `*Reader`/`*Writer` classes are character streams.
* `System.in` is `InputStream`; `System.out`/`System.err` are `PrintStream`.
* `InputStreamReader`/`OutputStreamWriter` bridge bytes <-> characters with a charset.
* `BufferedInputStream`/`BufferedOutputStream`/`BufferedReader`/`BufferedWriter` add buffering.
* `BufferedInputStream`, `BufferedReader`, `ByteArrayInputStream`, `StringReader` support mark/reset; `FileInputStream` does not.
* `PrintStream` is byte output with `print`/`println`/`printf`/`format`; `PrintWriter` is its character counterpart.
* `DataInputStream`/`DataOutputStream` read/write primitives/strings in binary.
* `ObjectInputStream`/`ObjectOutputStream` serialize/deserialize object graphs.
* `SequenceInputStream` concatenates input streams; `ByteArrayInputStream`/`ByteArrayOutputStream` use memory arrays; `StringReader`/`StringWriter` use strings/chars.

#### Stream Methods
| Operation | Byte Stream | Character Stream |
| :--- | :--- | :--- |
| Read one unit | `int read()` (`0..255` or `-1`) | `int read()` (`0..65535` or `-1`) |
| Read array | `read(byte[])`, `read(byte[],off,len)` | `read(char[])`, `read(char[],off,len)` |
| Read all/part | `readAllBytes()`, `readNBytes(int)` | `transferTo(Writer)`; loop read |
| Write one unit | `write(int)` (low 8 bits) | `write(int)` (low 16 bits/char) |
| Write array | `write(byte[])`, `write(byte[],off,len)` | `write(char[])`, `write(String)` |
| Skip | `skip(long)` returns actual; `skipNBytes(long)` throws `EOFException` | `skip(long)` |
| Position | `markSupported/mark/reset` (stream-dependent) | `markSupported/mark/reset` (reader-dependent) |
| Flush/close | `flush()`, `close()` | `flush()`, `close()` |
| Line reading | — | `BufferedReader.readLine()` (`null` at EOF), `lines()` |
| Line writing | — | `BufferedWriter.newLine()` |
| Copy helper | `InputStream.transferTo(OutputStream)` | `Reader.transferTo(Writer)` |

### D. Serialization, Console, and High-Yield Rules

#### Serialization
* `Serializable` is a marker interface; no methods.
* All reachable non-transient, non-static fields must be serializable; otherwise checked `NotSerializableException`.
* `transient` fields default after deserialization; `static` fields are not serialized.
* `serialVersionUID` should be `private static final long`; mismatch -> checked `InvalidClassException`.
* Serializable class constructors do not run on deserialization; first nonserializable superclass no-arg constructor runs; missing accessible no-arg constructor -> `InvalidClassException`.
* `Externalizable` requires public class + public no-arg constructor; constructor runs, then `writeExternal`/`readExternal`.
* `ObjectOutputStream.writeObject` declares `IOException`; `ObjectInputStream.readObject` declares `IOException` and `ClassNotFoundException`.
* Empty stream -> `EOFException`; bad header -> `StreamCorruptedException`; missing class -> `ClassNotFoundException`; after all objects -> `EOFException`; wrong cast -> unchecked `ClassCastException`.
* `writeObject(null)`/`readObject()` round-trips `null`.
* Custom hooks exact signatures:
  * `private void writeObject(ObjectOutputStream out) throws IOException`
  * `private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException`
  * `defaultWriteObject()`/`defaultReadObject()` handle default fields.
* `writeReplace`/`readResolve` can replace serialized/deserialized objects; enums serialize by name.

#### Console and User I/O
* `System.console()` returns `java.io.Console` or `null`; always guard before use.
* `Console.readLine(...)` -> `String` (input echoed; at EOF `null`); `readPassword(...)` -> `char[]` (no echo; at EOF `null`); `printf`/`format` return `Console`; `writer()`/`reader()`; `flush()`.
* `readPassword` returns `char[]` not `String`; clear with `Arrays.fill`.
* `Console` methods do not declare checked `IOException`; I/O failure can throw unchecked `IOError`.
* `System.out`/`System.err` are `PrintStream`; print methods do not declare `IOException`; check `checkError()`.
* `PrintWriter(out, true)` auto-flushes on `println`/`printf`/`format`, not every write.
* Do not close `System.in`, `System.out`, `System.err`; closing wrapper closes underlying standard stream. Flush prompts before reading.
* `BufferedReader.readLine()` at EOF returns `null`; `Scanner.nextInt()` mismatches throw `InputMismatchException` (unchecked) and missing tokens throw `NoSuchElementException`.

#### Resource and Exception Rules
* `IOException` is checked; `UncheckedIOException` wraps I/O failures from lazy streams; `InvalidPathException` is unchecked.
* `Files` operations throw checked `IOException` subclasses (`NoSuchFileException`, `FileAlreadyExistsException`, `DirectoryNotEmptyException`, `AtomicMoveNotSupportedException`, `FileSystemLoopException`).
* `Files.walk`/`find`/`lines`/`list`/`newDirectoryStream` resources must be closed with try-with-resources.
* `Files` whole-file helpers load all content into memory; prefer streaming/lazy lines for large files.
* `Files.copy` of a directory is shallow; recursive copy/delete requires walking the tree.
* `Files.copy`/`move` do not create missing target parents.
* `Path.normalize` is lexical; `Path.toRealPath` resolves symlinks and requires existence.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Path p = Path.of("a", "b");` | **Valid** | Relative two-part path. |
| `Path p = new Path("a");` | **Compiler Error** | `Path` is an interface. |
| `Path.of("/a/b").endsWith("/b")` | **Valid output:** `false` | Suffix with root is absolute; element-wise mismatch. |
| `Path.of("/a/b").normalize()` | **Valid output:** `/a/b` | No `.`/`..` to remove. |
| `Path.of("/a/b").resolve("/c")` | **Valid output:** `/c` | Absolute argument replaces base. |
| `Path.of("/a/b").relativize(Path.of("c"))` | **Runtime Exception** | `IllegalArgumentException` mixing absolute/relative. |
| `Files.exists(missing)` | **Valid output:** `false` | No exception for missing path. |
| `Files.delete(missing)` | **Runtime Exception** | Checked `NoSuchFileException`. |
| `Files.deleteIfExists(missing)` | **Valid output:** `false` | Safe delete form. |
| `Files.createFile(existing)` | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.copy(source, existingTarget)` | **Runtime Exception** | Checked `FileAlreadyExistsException` without `REPLACE_EXISTING`. |
| `Files.copy(sourceDir, targetDir)` | **Valid; shallow** | Target directory created without children. |
| `Files.move(source, existingTarget, REPLACE_EXISTING)` | **Valid** if replaceable | Replaces target when supported. |
| `Files.readString(missing)` | **Runtime Exception** | Checked `NoSuchFileException`. |
| `Files.writeString(existing, "x")` | **Valid; truncates** | Default create/truncate/write. |
| `Files.writeString(existing, "x", APPEND)` | **Valid; appends** | Preserves existing bytes. |
| `Files.writeString(missing, "x", APPEND)` | **Runtime Exception** | Checked `NoSuchFileException`; supply `CREATE` to create missing files. |
| `Files.writeString(existing, "x", APPEND, TRUNCATE_EXISTING)` | **Runtime Exception** | Unchecked `IllegalArgumentException`. |
| `Files.write(path, List.of("a", "b"))` | **Valid** | Writes `a`+newline+`b`+newline. |
| `Files.readAllLines(path)` | **Valid** | Returns `List<String>` without terminators. |
| `Files.lines(path)` without closing stream | **Resource leak** | Open file handle; use try-with-resources. |
| `Files.newInputStream(missing)` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `new FileInputStream(missing)` | **Runtime Exception** | Checked `FileNotFoundException`. |
| `InputStream.read()` at EOF | **Valid output:** `-1` | EOF sentinel. |
| `BufferedReader.readLine()` at EOF | **Valid output:** `null` | EOF sentinel for lines. |
| `OutputStream.write(256)` | **Valid**; writes byte `0` | Low 8 bits. |
| `new BufferedReader(new FileInputStream(file))` | **Compiler Error** | Needs a `Reader`; wrap with `InputStreamReader`. |
| `new InputStreamReader(in, UTF_8)` | **Valid** | Decodes bytes to characters. |
| `PrintWriter.println("x")` without `IOException` handling | **Compiles** | Print methods do not declare checked `IOException`. |
| `System.out.printf("%d", "x")` | **Runtime Exception** | Unchecked `IllegalFormatConversionException`. |
| `System.out.close(); System.out.println("x");` | **No output/no exception**; `checkError()` true | `PrintStream` suppresses post-close write failure. |
| `System.console()` in redirected environment | **Valid output:** `null` | No interactive console. |
| `System.console().readLine()` when console is null | **Runtime Exception** | Unchecked `NullPointerException`. |
| `console.readPassword()` assigned to `String` | **Compiler Error** | Returns `char[]`, not `String`. |
| `Console.readLine()` at EOF | **Valid output:** `null` | EOF sentinel. |
| `Files.readAttributes(missing, BasicFileAttributes.class)` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `Files.walk(dir, -1)` | **Runtime Exception** | Unchecked `IllegalArgumentException`. |
| `Files.walk(dir)` used as non-closed stream | **Resource leak** | Directory stream must be closed. |
| `Files.walk(dir, FOLLOW_LINKS)` on cyclic links | **Runtime Exception on terminal op** | `UncheckedIOException` wrapping `FileSystemLoopException`. |
| `Files.newDirectoryStream(filePath)` | **Runtime Exception** | Checked `NotDirectoryException`/`IOException`. |
| `glob:*.java` matching `dir/A.java` | **Valid output:** `false` | `*` does not cross separator; matches single component. |
| `glob:**.java` matching `dir/A.java` | **Valid output:** `true` | `**` crosses directories. |
| Class not implementing `Serializable` passed to `writeObject` | **Runtime Exception** | Checked `NotSerializableException`. |
| `transient` field after deserialization | **Valid output:** default (`null`/`0`/`false`) | Transient fields skipped. |
| `static` field after deserialization | **Current class value** | Static fields not serialized. |
| `ObjectInputStream.readObject()` on empty stream | **Runtime Exception** | Checked `EOFException`. |
| `readObject()` on corrupt header | **Runtime Exception** | Checked `StreamCorruptedException`. |
| Mismatched `serialVersionUID` | **Runtime Exception** | Checked `InvalidClassException`. |
| Missing class during deserialization | **Runtime Exception** | Checked `ClassNotFoundException`. |
| `Externalizable` class missing public no-arg ctor | **Runtime Exception on deserialization** | Checked `InvalidClassException`. |
| `readObject()` returning wrong type cast | **Runtime Exception** | Unchecked `ClassCastException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Path and Files Review Tour
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.nio.file.StandardOpenOption;
import java.util.List;

public class PathFilesReviewDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("review-demo");
        Path file = dir.resolve("data.txt");
        try {
            Files.writeString(file, "alpha\nbeta\n", StandardOpenOption.CREATE_NEW);
            Files.writeString(file, "gamma\n", StandardOpenOption.APPEND);

            System.out.println(Files.readAllLines(file)); // [alpha, beta, gamma]
            System.out.println(Files.size(file)); // 17

            Path copy = dir.resolve("copy.txt");
            Files.copy(file, copy);
            System.out.println(Files.mismatch(file, copy)); // -1
            System.out.println(Files.isSameFile(file, copy)); // false

            Path moved = dir.resolve("moved.txt");
            Files.move(copy, moved, StandardCopyOption.REPLACE_EXISTING);
            System.out.println(Files.exists(copy)); // false
            System.out.println(Files.exists(moved)); // true

            Path normalized = Path.of("/tmp/dir/../other/./file.txt").normalize();
            System.out.println(normalized); // /tmp/other/file.txt
            System.out.println(Path.of("/a/b").relativize(Path.of("/a/c"))); // ../c
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir.resolve("moved.txt"));
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// [alpha, beta, gamma]
// 17
// -1
// false
// false
// true
// /tmp/other/file.txt
// ../c
```

### B. I/O Streams and `Files` Review Tour
```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Collectors;

public class IoReviewDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("io-review-demo");
        Path file = dir.resolve("lines.txt");
        try {
            try (BufferedWriter writer = Files.newBufferedWriter(file)) {
                writer.write("one");
                writer.newLine();
                writer.write("two");
                writer.newLine();
            }

            try (BufferedReader reader = Files.newBufferedReader(file)) {
                System.out.println(reader.readLine()); // one
                System.out.println(reader.readLine()); // two
                System.out.println(reader.readLine()); // null
            }

            System.out.print(Files.readString(file)); // one/two with newlines
            try (var lines = Files.lines(file)) {
                List<String> upper = lines.map(String::toUpperCase)
                    .collect(Collectors.toList());
                System.out.println(upper); // [ONE, TWO]
            }

            byte[] bytes = "abc".getBytes(StandardCharsets.UTF_8);
            try (var in = new java.io.ByteArrayInputStream(bytes)) {
                System.out.println(in.read()); // 97
                System.out.println(in.readAllBytes().length); // 2
            }
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// one
// two
// null
// one
// two
// [ONE, TWO]
// 97
// 2
```

### C. Serialization and Console Review
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.Console;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class SerializationConsoleReviewDemo {
    static class Item implements Serializable {
        private static final long serialVersionUID = 1L;
        String name = "item";
        transient int cache = 5;
    }

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (ObjectOutputStream out = new ObjectOutputStream(bytes)) {
            out.writeObject(new Item());
        }

        try (ObjectInputStream in =
                 new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray()))) {
            Item item = (Item) in.readObject();
            System.out.println(item.name); // item
            System.out.println(item.cache); // 0 (transient default)
        }

        Console console = System.console();
        System.out.println(console == null); // true in redirected/non-interactive runs
        if (console != null) {
            String line = console.readLine("Prompt: ");
            System.out.println(line != null); // true if input supplied
        }
    }
}
// Output (when no interactive console is attached):
// item
// 0
// true
```
