# Operating on File and Path (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: `File` vs. `Files`, existence and status checks, `IOException` handling, NIO.2 option types, creating/copying/moving/deleting files and directories, attributes, and comparing files.

---

## 1. Core Concepts & Exam Rules

### A. Using Shared Functionality: `File` and `Files`
* `java.nio.file.Files` is a utility class of **static** methods operating on `Path` objects; it cannot be instantiated.
* Most `Files` methods:
  * Accept `Path` (and sometimes `Path` options/attributes).
  * Declare checked `IOException` (or subclasses) when they touch the file system.
  * Use NIO.2 options such as `LinkOption`, `CopyOption`, `StandardCopyOption`, and `StandardOpenOption`.
* Common checks on both APIs:
  | Task | `File` (legacy) | `Files` (NIO.2) |
  | :--- | :--- | :--- |
  | Exists | `file.exists()` | `Files.exists(path, LinkOption...)` |
  | Directory | `file.isDirectory()` | `Files.isDirectory(path, LinkOption...)` |
  | Regular file | `file.isFile()` | `Files.isRegularFile(path, LinkOption...)` |
  | Readable/writable/executable | `canRead()`, `canWrite()`, `canExecute()` | `Files.isReadable`, `isWritable`, `isExecutable` |
  | Hidden | `file.isHidden()` (throws `IOException`) | `Files.isHidden(path)` (throws `IOException`) |
  | Size | `file.length()` (returns `0`/unspecified on error) | `Files.size(path)` (throws `IOException`) |
  | Last modified | `file.lastModified()` (`long` millis) | `Files.getLastModifiedTime(path)` (`FileTime`) |
  | Delete | `file.delete()` (`boolean`) | `Files.delete(path)` / `deleteIfExists(path)` |
  | Rename/move | `file.renameTo(other)` (platform-dependent) | `Files.move(source, target, CopyOption...)` |
* `Files.exists(path)` returns `false` if the file does not exist or existence cannot be determined; `Files.notExists(path)` returns `true` only when it is determined not to exist. They are not exact logical complements when access is denied.
* `Files.exists`/`isDirectory`/`isRegularFile` follow symbolic links by default; pass `LinkOption.NOFOLLOW_LINKS` to inspect the link itself.
* `Files.isSymbolicLink(path)` tests whether the path itself is a symbolic link (no `LinkOption`).
* `Files.isRegularFile` is not simply "not a directory": symlinks, devices, sockets, and broken links return `false` (without following for broken links).
* `Files.size(path)` returns bytes as `long`; behavior for directories is implementation-specific and not a meaningful file length.
* `Files.isHidden`, `getLastModifiedTime`, `setLastModifiedTime`, `getOwner`, `setOwner`, `readAttributes`, `getAttribute`, and `setAttribute` may throw checked `IOException`.
* Many `File` methods do not throw checked `IOException` (they often return `false`/`0`/`null` on failure), but some—such as `createNewFile()`, `isHidden()`, and `getCanonicalPath()`—do declare checked `IOException`; `Files` consistently uses checked exceptions for I/O failures.
* `File.list()` returns `String[]` or `null` if not a directory/IO error; `File.listFiles()` returns `File[]` or `null`.
* Legacy `File` still appears in exam questions and older library APIs; convert with `file.toPath()` and `path.toFile()`.

### B. Handling Methods That Declare `IOException`
* `IOException` is a **checked** exception in `java.io`; calling `Files` methods that declare it requires `catch (IOException ...)`, a `throws IOException` declaration, or a try-with-resources that propagates it.
* Common checked `java.nio.file` exceptions (all subclasses of `IOException` via `FileSystemException` except where noted):
  | Exception | Typical cause |
  | :--- | :--- |
  | `NoSuchFileException` | Source/target does not exist when required. |
  | `FileAlreadyExistsException` | Creating/moving/copying onto an existing target without replacement, or `createFile` on existing file. |
  | `DirectoryNotEmptyException` | Deleting/moving a non-empty directory where an empty directory is required. |
  | `NotDirectoryException` | Directory operation on a non-directory path. |
  | `AccessDeniedException` | Insufficient permissions/access. |
  | `FileSystemLoopException` | Symbolic-link cycle encountered while following links. |
  | `AtomicMoveNotSupportedException` | `ATOMIC_MOVE` requested but not supported by the file store. |
  | `FileSystemException` | General file-system failure (parent of the specific exceptions above). |
* `InvalidPathException` is **unchecked** (extends `IllegalArgumentException`) and is thrown for invalid path syntax before a file operation runs.
* `SecurityException` is **unchecked** and may be thrown if a security manager rejects access (rare in modern Java).
* Some stream/attribute operations throw **`UncheckedIOException`** when a lazy stream fails after the method returned (for example, `Files.lines`/`Files.walk` during traversal). `UncheckedIOException` is unchecked and wraps the underlying `IOException`.
* `IOException` must be handled even if the file is known to exist; the compiler checks types, not runtime state.
* Method declarations like `public static void main(String[] args) throws IOException` avoid catching, but the caller/JVM handles the exception; library methods should handle or propagate deliberately.

### C. Providing NIO.2 Optional Parameters
* NIO.2 uses varargs option interfaces/types:
  | Type | Enum/values | Used by |
  | :--- | :--- | :--- |
  | `LinkOption` | `NOFOLLOW_LINKS` | `exists`, `isDirectory`, `copy`, attribute methods, etc. |
  | `StandardCopyOption` (implements `CopyOption`) | `REPLACE_EXISTING`, `COPY_ATTRIBUTES`, `ATOMIC_MOVE` | `Files.copy`, `Files.move` |
  | `StandardOpenOption` (implements `OpenOption`) | `READ`, `WRITE`, `APPEND`, `TRUNCATE_EXISTING`, `CREATE`, `CREATE_NEW`, `DELETE_ON_CLOSE`, `SPARSE`, `SYNC`, `DSYNC` | `Files.newInputStream`, `newOutputStream`, `newBufferedReader`/`newBufferedWriter`, `write` |
  | `FileVisitOption` | `FOLLOW_LINKS` | `Files.walk`, `Files.find`, `Files.walkFileTree` |
  | `FileAttribute<T>` | For example `PosixFilePermissions.asFileAttribute(...)` | `createFile`, `createDirectory`, `createDirectories`, `createTempFile`, `createTempDirectory` |
* Options are optional: omit them to use defaults (for example, `Files.copy` does **not** overwrite an existing target by default).
* Passing a null option array or null element can cause `NullPointerException`; pass only supported options for the operation.
* `LinkOption.NOFOLLOW_LINKS`:
  * `Files.exists(link, NOFOLLOW_LINKS)` checks the link itself.
  * `Files.copy(link, target, NOFOLLOW_LINKS)` copies the symbolic link itself rather than its target.
  * Attribute reads with `NOFOLLOW_LINKS` return link attributes where supported.
* `StandardCopyOption.REPLACE_EXISTING`: replaces an existing target if possible; required when target already exists.
* `StandardCopyOption.COPY_ATTRIBUTES`: attempts to copy basic attributes such as last-modified time; may fail/ignore unsupported attributes.
* `StandardCopyOption.ATOMIC_MOVE`: requests an atomic move; if unsupported, throws checked `AtomicMoveNotSupportedException`. When specified, it takes precedence over other move options.
* `StandardCopyOption` and `LinkOption` are enums/implementations of `CopyOption`; don't confuse them with `StandardOpenOption` (I/O opening behavior).
* Glob and regex matching use `FileSystems.getDefault().getPathMatcher("glob:...")` or `"regex:..."`; `PathMatcher.matches(Path)` tests the whole path according to the syntax.

### D. Interacting with NIO.2 Paths and Creating Files
* `Files.createFile(Path first, FileAttribute<?>... attrs)`:
  * Creates an **empty file**; parent directory must already exist.
  * Throws `FileAlreadyExistsException` if the path already exists.
  * Throws `NoSuchFileException` if the parent does not exist (or `IOException` for other failures).
* `Files.createDirectory(Path dir, FileAttribute<?>... attrs)`:
  * Creates one directory; parent must already exist.
  * Throws `FileAlreadyExistsException` if the path exists.
* `Files.createDirectories(Path dir, FileAttribute<?>... attrs)`:
  * Creates the target directory and any missing parent directories.
  * If the path already exists as a directory, returns it without error.
  * If it exists as a file (or a parent is a file), throws `FileAlreadyExistsException`.
* `Files.createTempFile(prefix, suffix, attrs...)` / `createTempFile(dir, prefix, suffix, attrs...)`:
  * Creates a new empty temporary file in the default temporary directory or specified directory.
  * Prefix/suffix shape the generated filename; returns the created `Path`.
* `Files.createTempDirectory(...)` creates a temporary directory.
* `Files.createSymbolicLink(Path link, Path existing)`:
  * Creates a symbolic link at `link` pointing to `existing`; `existing` need not exist (a dangling link is allowed).
  * Parent of `link` must exist; file store must support symbolic links; failure may throw `IOException`/`UnsupportedOperationException`.
* `Files.readSymbolicLink(Path link)` returns the link target as a `Path`.
* `Files.createLink(Path link, Path existing)` creates a hard link to an existing file (same file store; implementation/platform dependent).
* Directory listing:
  * `Files.list(Path dir)` returns a lazy `Stream<Path>` of direct children (not recursive); close it with try-with-resources.
  * `Files.newDirectoryStream(Path dir, String glob)` returns a `DirectoryStream<Path>` of direct children matching an optional glob; `DirectoryStream` is `Iterable<Path>` and must be closed.
  * Neither lists contents recursively (use `Files.walk`/`Files.find` for that).

### E. Creating, Moving, Copying, and Deleting Files and Directories
* **Copy:** `Files.copy(Path source, Path target, CopyOption... options)`
  * Source must exist; otherwise `NoSuchFileException`.
  * Fails with `FileAlreadyExistsException` if target exists and `REPLACE_EXISTING` is absent.
  * Copying a **directory** copies only that directory (creates an empty directory at target); it does **not** copy its children.
  * By default, a symbolic link is followed and the target's contents are copied; use `LinkOption.NOFOLLOW_LINKS` to copy the link itself.
  * `COPY_ATTRIBUTES` requests copying basic attributes.
  * Overloads copy between streams and paths: `Files.copy(InputStream, Path, CopyOption...)` and `Files.copy(Path, OutputStream)`.
* **Move:** `Files.move(Path source, Path target, CopyOption... options)`
  * Moves/renames a file or directory; source must exist.
  * Fails with `FileAlreadyExistsException` if target exists and `REPLACE_EXISTING` is absent (even if target is an empty directory).
  * `REPLACE_EXISTING` can replace an existing file (or an empty directory with another directory when supported); replacing a non-empty directory fails.
  * `ATOMIC_MOVE` requests all-or-nothing rename semantics; across file stores or unsupported file systems throws `AtomicMoveNotSupportedException`.
  * Moving a directory moves the directory itself (and its contents as part of the directory rename); it does not copy recursively via `COPY_ATTRIBUTES`.
* **Delete:** `Files.delete(Path path)`
  * Deletes a file, symbolic link, or **empty** directory; does not follow symbolic links when deleting the link.
  * Throws `NoSuchFileException` if path does not exist.
  * Throws `DirectoryNotEmptyException` if directory still contains entries.
  * `Files.deleteIfExists(Path path)` returns `false` if the path does not exist, `true` if deleted; still throws `DirectoryNotEmptyException` for non-empty directories.
  * Deleting a read-only file may fail with `AccessDeniedException` on some platforms.
* Copying and deleting are **not recursive** for directories (copy creates an empty target directory; delete requires the directory to be empty). Moving a directory renames/moves the directory and its contents when the file store supports it, but may fail across stores; deleting a non-empty tree requires walking the tree and deleting children first (see advanced APIs).
* Directory move/copy behavior across file stores is implementation-dependent; `ATOMIC_MOVE` gives the strictest guarantees and may fail when crossing stores.
* `Files.copy`/`Files.move` do not create missing parent directories of the target; ensure target parent exists.

### F. File Attributes and Comparing Files
* Read basic attributes in one call:
  ```java
  BasicFileAttributes attrs = Files.readAttributes(path, BasicFileAttributes.class);
  ```
  * `BasicFileAttributes` methods include `isDirectory()`, `isRegularFile()`, `isSymbolicLink()`, `isOther()`, `size()`, `creationTime()`, `lastModifiedTime()`, `lastAccessTime()`, `fileKey()`.
  * `FileTime` represents timestamps; `toInstant()` or `toMillis()` converts; `FileTime.from(Instant)` creates one.
  * By default attributes follow links; pass `LinkOption.NOFOLLOW_LINKS` as additional `readAttributes` argument to inspect the link itself.
* `Files.getLastModifiedTime(path)`, `Files.setLastModifiedTime(path, FileTime)`, `Files.getOwner(path)`, `Files.setOwner(path, UserPrincipal)`.
* Generic attribute access:
  * `Files.getAttribute(path, "size")` and `Files.getAttribute(path, "basic:size")` both read basic size.
  * `Files.setAttribute(path, "basic:lastModifiedTime", fileTime)`.
  * Attribute names use `view:name` (for example `basic:size`, `posix:permissions`, `dos:hidden`); view support is platform-dependent (`Files.getFileStore(path).supportsFileAttributeView(...)`).
* `Files.isSameFile(Path p1, Path p2)`:
  * Returns `true` if both paths refer to the same actual file, resolving symbolic links and equivalent paths.
  * Can identify hard links/symlinks pointing to the same underlying file.
  * Throws checked `IOException` if existence/access cannot be determined.
* `Files.mismatch(Path p1, Path p2)`:
  * Returns `-1L` if the contents are identical (same byte sequence).
  * Otherwise returns the position (zero-based byte offset) of the first mismatched byte.
  * Returns the smaller length when one file is a prefix of the other.
  * Throws checked `IOException` if either file cannot be read.
* `Files.isSameFile` compares file identity, not contents; `Files.mismatch` compares contents, not identity.

---

### G. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| Calling `Files.createFile(path)` without catch/throws `IOException` | **Compiler Error** | `IOException` is checked and must be handled or declared. |
| `Files.createFile(path)` when file already exists | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.createFile(path)` when parent directory is missing | **Runtime Exception** | Checked `NoSuchFileException` / `IOException`. |
| `Files.createDirectory(path)` when parent missing | **Runtime Exception** | Checked `NoSuchFileException` (parents must exist). |
| `Files.createDirectories(path)` when parents missing | **Valid** | Creates all missing directories. |
| `Files.createDirectories(path)` when `path` exists as a file | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.createDirectories(path)` when `path` exists as a directory | **Valid; no-op** | Returns the existing directory path. |
| `Files.copy(source, target)` when target exists, no options | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.copy(source, target, REPLACE_EXISTING)` when target exists | **Valid** | Existing target replaced (if deletable). |
| `Files.copy(sourceDir, targetDir)` for a directory with children | **Valid; shallow copy** | Creates `targetDir` empty; children are **not** copied. |
| `Files.copy(missing, target)` | **Runtime Exception** | Checked `NoSuchFileException`. |
| `Files.move(source, target)` when target exists, no options | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.move(source, target, ATOMIC_MOVE)` across file stores/unsupported FS | **Runtime Exception** | Checked `AtomicMoveNotSupportedException`. |
| `Files.delete(nonEmptyDir)` | **Runtime Exception** | Checked `DirectoryNotEmptyException`. |
| `Files.delete(missing)` | **Runtime Exception** | Checked `NoSuchFileException`. |
| `Files.deleteIfExists(missing)` | **Valid output:** `false` | No exception for missing path. |
| `Files.deleteIfExists(nonEmptyDir)` | **Runtime Exception** | Still throws `DirectoryNotEmptyException`. |
| `Files.delete(symlink)` | **Valid** | Deletes the link itself, not its target. |
| `Files.exists(path, LinkOption.NOFOLLOW_LINKS)` on a broken symlink | **Valid output:** `true` | Link entry exists even though its target does not. |
| `Files.exists(path)` on a broken symlink | **Valid output:** `false` | Follows the link; target is missing. |
| `Files.size(path)` on a missing file | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `File.length()` on a missing file | **Valid output:** `0` | Legacy `File` returns `0` rather than throwing. |
| `Files.isSameFile(p1, p2)` for two paths to same file | **Valid output:** `true` | Compares actual file identity (follows symlinks). |
| `Files.mismatch(fileA, fileB)` for identical contents | **Valid output:** `-1` | No mismatching byte. |
| `Files.mismatch(fileA, fileB)` for files differing at byte 2 | **Valid output:** `2` | Zero-based offset of first mismatch. |
| `Path.of("bad\0path")` | **Runtime Exception** | Unchecked `InvalidPathException`. |
| Passing an unsupported option/attribute to a provider (for example POSIX attrs on Windows) | **Runtime Exception** | Unchecked `UnsupportedOperationException` or checked `IOException`, depending on the operation and provider. |
| Calling `Files.list(dir)` and not closing returned stream | **Resource leak** | Stream holds an open directory handle; use try-with-resources. |
| `Files.copy(path, outputStream)` | **Valid** | Copies file bytes to stream; does not close the supplied output stream. |
| `Files.copy(inputStream, path)` | **Valid** | Copies stream bytes to file; does not close the supplied input stream. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creating Directories, Files, and Cleaning Up
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CreateFilesDemo {
    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("nio-create-demo");
        try {
            Path nested = root.resolve("logs/2025");
            System.out.println(Files.exists(nested)); // false
            Files.createDirectories(nested);
            System.out.println(Files.isDirectory(nested)); // true

            Path file = nested.resolve("app.log");
            Files.createFile(file);
            System.out.println(Files.exists(file)); // true
            System.out.println(Files.size(file)); // 0

            try {
                Files.createFile(file); // already exists
            } catch (java.nio.file.FileAlreadyExistsException e) {
                System.out.println("already exists"); // already exists
            }

            try (var children = Files.list(root)) {
                System.out.println(children.count()); // 1
            }
        } finally {
            // Delete in reverse order because directories must be empty.
            Path appLog = root.resolve("logs/2025/app.log");
            Files.deleteIfExists(appLog);
            Files.deleteIfExists(root.resolve("logs/2025"));
            Files.deleteIfExists(root.resolve("logs"));
            Files.deleteIfExists(root);
        }
    }
}
// Output:
// false
// true
// true
// 0
// already exists
// 1
```

### B. Copy, Move, Replace, and Delete
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

public class CopyMoveDeleteDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("nio-copy-demo");
        try {
            Path source = dir.resolve("source.txt");
            Files.writeString(source, "hello");
            Path copy = dir.resolve("copy.txt");

            Files.copy(source, copy);
            System.out.println(Files.readString(copy)); // hello

            try {
                Files.copy(source, copy);
            } catch (java.nio.file.FileAlreadyExistsException e) {
                System.out.println("copy failed without REPLACE_EXISTING"); // copy failed without REPLACE_EXISTING
            }

            Files.copy(source, copy, StandardCopyOption.REPLACE_EXISTING);
            System.out.println(Files.mismatch(source, copy)); // -1

            Path moved = dir.resolve("renamed.txt");
            Files.move(copy, moved);
            System.out.println(Files.exists(copy)); // false
            System.out.println(Files.exists(moved)); // true

            Files.delete(moved);
            System.out.println(Files.deleteIfExists(moved)); // false

            // Copying a directory is shallow (children are not copied).
            Path sourceDir = dir.resolve("srcdir");
            Files.createDirectory(sourceDir);
            Files.writeString(sourceDir.resolve("child.txt"), "x");
            Path targetDir = dir.resolve("targetdir");
            Files.copy(sourceDir, targetDir);
            try (var children = Files.list(targetDir)) {
                System.out.println(children.count()); // 0
            }

            Files.delete(sourceDir.resolve("child.txt"));
            Files.delete(sourceDir);
            Files.delete(targetDir);
        } finally {
            Files.deleteIfExists(dir.resolve("source.txt"));
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// hello
// copy failed without REPLACE_EXISTING
// -1
// false
// true
// false
// 0
```

### C. `Files.mismatch` Offset and `isSameFile`
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CompareFilesDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("nio-compare-demo");
        try {
            Path a = dir.resolve("a.bin");
            Path b = dir.resolve("b.bin");
            Path link = dir.resolve("link.bin");

            Files.writeString(a, "abc");
            Files.writeString(b, "abd");
            System.out.println(Files.mismatch(a, b)); // 2

            Files.writeString(b, "abc");
            System.out.println(Files.mismatch(a, b)); // -1

            Files.createSymbolicLink(link, a);
            System.out.println(Files.isSymbolicLink(link)); // true
            System.out.println(Files.isSameFile(a, link)); // true
            System.out.println(Files.exists(link)); // true

            Files.writeString(b, "abcd");
            System.out.println(Files.mismatch(a, b)); // 3 (a is a prefix of b)
        } finally {
            Files.deleteIfExists(dir.resolve("link.bin"));
            Files.deleteIfExists(dir.resolve("a.bin"));
            Files.deleteIfExists(dir.resolve("b.bin"));
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// 2
// -1
// true
// true
// true
// 3
```

### D. Basic Attributes and Legacy `File`
```java
import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.attribute.BasicFileAttributes;

public class AttributesDemo {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("attrs-demo", ".txt");
        try {
            Files.writeString(file, "hello");
            BasicFileAttributes attrs =
                Files.readAttributes(file, BasicFileAttributes.class);

            System.out.println(attrs.isRegularFile()); // true
            System.out.println(attrs.isDirectory()); // false
            System.out.println(attrs.size()); // 5
            System.out.println(attrs.lastModifiedTime() != null); // true

            System.out.println(Files.getAttribute(file, "size")); // 5
            System.out.println(Files.getAttribute(file, "basic:size")); // 5

            File legacy = file.toFile();
            System.out.println(legacy.isFile()); // true
            System.out.println(legacy.length()); // 5
            System.out.println(legacy.exists()); // true
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// true
// false
// 5
// true
// 5
// 5
// true
// 5
// true
```

### E. DirectoryListing and `DirectoryStream` Glob
```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class DirectoryListingDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("nio-list-demo");
        try {
            Files.writeString(dir.resolve("A.java"), "class A {}");
            Files.writeString(dir.resolve("B.txt"), "text");
            Files.createDirectory(dir.resolve("sub"));

            try (var entries = Files.list(dir)) {
                System.out.println(entries.count()); // 3
            }

            try (DirectoryStream<Path> javaFiles =
                     Files.newDirectoryStream(dir, "*.java")) {
                for (Path p : javaFiles) {
                    System.out.println(p.getFileName()); // A.java
                }
            }
        } finally {
            Files.deleteIfExists(dir.resolve("A.java"));
            Files.deleteIfExists(dir.resolve("B.txt"));
            Files.deleteIfExists(dir.resolve("sub"));
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// 3
// A.java
```

### F. Checked Exception Trap in a Helper Method
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CheckedExceptionDemo {
    static void writeUnsafe(Path path) { // does not declare IOException
        // DOES NOT COMPILE: unreported IOException from Files.writeString
        // Files.writeString(path, "data");
    }

    static void writeSafe(Path path) throws IOException {
        Files.writeString(path, "data");
    }

    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("checked-demo", ".txt");
        try {
            writeSafe(file);
            System.out.println(Files.readString(file)); // data
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// data
```
