# Referencing Files and Directories (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: `FileSystem`, `Path` and `Paths` creation, path components, relative/absolute paths, `resolve`/`relativize`/`normalize`, path comparison, and `File`/`Path`/`URI` conversion.

---

## 1. Core Concepts & Exam Rules

### A. Conceptualizing the File System
* A **file system** is the organization of files and directories, typically rooted at a drive (Windows) or `/` (Unix-like systems).
* `java.nio.file.FileSystems` provides access to file systems:
  * `FileSystems.getDefault()` returns the default `FileSystem` (the platform's file system).
  * `FileSystems.newFileSystem(...)` can create other file systems (for example, ZIP/JAR file systems).
* `FileSystem` common methods:
  | Method | Description |
  | :--- | :--- |
  | `getSeparator()` | Name separator for paths (`/` on Unix, `\` on Windows). |
  | `getPath(String first, String... more)` | Builds a `Path` using the file system's provider. |
  | `getPathMatcher(String syntaxAndPattern)` | Creates a `PathMatcher` (for example `glob:*.java`). |
  | `getRootDirectories()` | Iterable of root paths (for example `/`). |
  | `getFileStores()` | Iterable of underlying storage/file stores. |
  | `supportedFileAttributeViews()` | Supported attribute views (for example `basic`, `posix`, `dos`). |
* `File.separator` is the legacy `String` separator; `File.separatorChar` is the `char` version.
* The default file system is not a singleton you construct; it is obtained through `FileSystems.getDefault()`.

### B. Creating a `File` or `Path`
* Earlier Java file API: `java.io.File`.
  * `new File("data")`, `new File(parent, "child")`, `new File("data", "child.txt")`.
  * `File` does not require the file to exist.
  * `file.toPath()` converts to a `Path`; `path.toFile()` converts back to a `File` (supported for the default provider).
* NIO.2 API: `java.nio.file.Path` is an **interface** representing a path in a file system.
  * `Path.of(String first, String... more)` (Java 11+) is the preferred factory.
  * `Paths.get(String first, String... more)` is the classic factory; returns a `Path`.
  * `Path.of(URI uri)` / `Paths.get(URI uri)` creates a path from a `file:` URI.
  * `FileSystems.getDefault().getPath(...)` also creates a `Path`.
* Examples:
  ```java
  Path p1 = Path.of("logs", "app.log");        // relative multi-part path
  Path p2 = Paths.get("/tmp", "data", "x.txt"); // absolute on Unix
  Path p3 = Path.of(URI.create("file:///tmp/x.txt"));
  ```
* `Path` objects can refer to files that do **not exist**. Creation and path manipulation are mostly syntax/API operations; existence is checked with `Files` or `toRealPath()`.
* `Path` implementations are immutable; operations such as `resolve`, `normalize`, and `getParent` return new `Path` objects.
* `Path` implements `Comparable<Path>`, `Iterable<Path>`, and `Watchable`; `File` does not implement `Path`.
* `Path` and `File` use platform path separators; in Java source strings, use `"\\"` to represent a literal backslash on Windows (or avoid hardcoding separators).

### C. Path Components and Symbols
* Common component methods:
  | Method | Behavior |
  | :--- | :--- |
  | `getFileName()` | Final name element; `null` for a root path. |
  | `getParent()` | Path without the final element; `null` if it has no parent (root or single relative name). |
  | `getRoot()` | Root component (`/` on Unix, drive root on Windows); `null` for a relative path. |
  | `getNameCount()` | Number of name elements; root is **not** counted; root has count `0`. |
  | `getName(int index)` | Name element at zero-based `index`; throws `IllegalArgumentException` if out of range. |
  | `subpath(int begin, int end)` | Slice of name elements; `begin` inclusive, `end` exclusive; validates bounds. |
  | `isAbsolute()` | Whether the path starts with a root component. |
  | `toAbsolutePath()` | Resolves a relative path against the current working directory (does not require existence or normalize). |
  | `toRealPath(LinkOption...)` | Returns an existing, absolute, canonical path with symlinks resolved (unless `NOFOLLOW_LINKS`); throws checked `IOException`. |
  | `toUri()` | Converts to a `file:` `URI`. |
* Path symbols:
  * `.` means the current directory.
  * `..` means the parent directory.
  * For example, `a/b/../c` normalizes to `a/c`.
* `normalize()` removes redundant `.` and resolves `..` **textually**; it does not check existence and does not resolve symbolic links.
  * `/a/./b/../c` -> `/a/c`.
  * `a/../../b` -> `../b` (the leading `..` cannot be cancelled with a missing parent).
* `Path` iteration yields name elements, not the root:
  ```java
  for (Path part : Path.of("a/b/c")) {
      System.out.println(part); // a, b, c
  }
  ```
* `getNameCount()` for `/` is `0`; `/a/b` has two names (`a`, `b`), while its root is `/`.
* `Path.of("/").getParent()` and `Path.of("/").getFileName()` return `null`.

### D. Resolving, Relativizing, and Comparing Paths
* `resolve(Path other)` / `resolve(String other)`:
  * If `other` is absolute, returns `other`.
  * Otherwise, joins `this` + `other`; does **not** normalize automatically.
  * `/a/b`.resolve(`/c`) -> `/c`.
  * `/a/b`.resolve(`../c`) -> `/a/b/../c` (call `normalize()` if desired).
* `resolveSibling(Path/String other)`: resolves against `getParent()`; useful for finding a sibling file. If `other` is absolute, returns `other`. If there is no parent, returns `other`.
* `relativize(Path other)` computes a relative path from `this` to `other`:
  * `/a/b`.relativize(`/a/c`) -> `../c`.
  * `/a`.relativize(`/a/b`) -> `b`.
  * Both paths must be both absolute or both relative; mixing absolute and relative throws `IllegalArgumentException` (for example, `"'other' is different type of Path"`).
  * Paths on different providers/roots (for example different Windows drives) cannot be relativized and throw `IllegalArgumentException`.
  * `relativize` is purely textual; it does not check existence.
* `startsWith(Path/String)` and `endsWith(Path/String)`:
  * Compare **path name elements**, not arbitrary string prefixes/suffixes.
  * `/a/b` starts with `/a` (but **not** `a`, because the path has a root component); it ends with `b` and `a/b`, but **does not** end with `/b` (an absolute suffix).
  * `endsWith("a/b")` matches when the trailing name elements are `a`, `b`.
* Equality:
  * `Path.equals` compares path representation/provider (syntactic); no file-system access.
  * `/a/../b` is not equal to `/b` until normalized; symlinks are not resolved by `equals`.
  * `Files.isSameFile(p1, p2)` checks whether both refer to the same actual file (following symlinks), throwing `IOException` if existence/access fails.
* `Path.compareTo` provides an ordering based on path elements; `Path` also implements `Comparable<Path>`.
* `toRealPath()` canonicalizes the path, resolves symlinks, and requires the target to exist; it throws `NoSuchFileException` (an `IOException`) if it does not.
* `toAbsolutePath()` does not check existence and may retain `.`/`..` segments; `toRealPath()` removes them and resolves links.
* `InvalidPathException` is an **unchecked** `IllegalArgumentException` subclass thrown when a path string has invalid syntax for the provider (for example, NUL characters).

### E. `Path`/`File` Conversion and Legacy Methods
* `File -> Path`: `file.toPath()`.
* `Path -> File`: `path.toFile()` (unsupported for non-default file system providers).
* Useful legacy `File` methods:
  * `getName()`, `getPath()`, `getAbsolutePath()`, `getCanonicalPath()` (throws `IOException`, resolves symlinks/`.`/`..`).
  * `getParent()`, `getParentFile()`.
  * `exists()`, `isDirectory()`, `isFile()`, `isHidden()`, `length()`, `lastModified()`.
  * `mkdir()`, `mkdirs()`, `delete()`, `renameTo()`, `list()`, `listFiles()`.
* New exam code generally uses `Path` and `Files`; recognize `File` methods in older code and conversion traps.
* `Path` has no direct `exists()` or `delete()` instance methods; use `Files.exists(path)` and `Files.delete(path)`.
* Both `File` and `Path` objects are path references, not open streams; they can refer to nonexistent targets.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Path.of("a", "b", "c")` | **Valid** | Creates relative multi-part path `a/b/c` (platform separator). |
| `Paths.get("a", "b")` assigned to `Path` | **Valid** | `Paths.get` returns `Path`. |
| `new Path("a")` | **Compiler Error** | `Path` is an interface; cannot be constructed with `new`. |
| `Path.of("/a").isAbsolute()` on Unix | **Valid output:** `true` | Starts with root `/`. |
| `Path.of("a/b").getRoot()` | **Valid output:** `null` | Relative path has no root. |
| `Path.of("/").getNameCount()` | **Valid output:** `0` | Root is not a name element. |
| `Path.of("/a/b").getName(2)` | **Runtime Exception** | `IllegalArgumentException` (index out of bounds; valid indexes 0, 1). |
| `Path.of("/a/b").subpath(0, 2)` | **Valid** | Returns `a/b`; end index is exclusive. |
| `Path.of("/a/./b/../c").normalize()` | **Valid output:** `/a/c` | Removes `.` and resolves lexical `..`; no file-system access. |
| `Path.of("/a/b").resolve("/c")` | **Valid output:** `/c` | Resolving an absolute other path returns `other`. |
| `Path.of("/a/b").resolve("../c")` | **Valid output:** `/a/b/../c` | `resolve` does not normalize automatically. |
| `Path.of("/a/b").relativize(Path.of("/a/c"))` | **Valid output:** `../c` | Relative path from `/a/b` to `/a/c`. |
| `Path.of("/a/b").relativize(Path.of("c"))` | **Runtime Exception** | `IllegalArgumentException`; cannot relativize absolute and relative paths together. |
| `Path.of("/a/b").startsWith("/a")` | **Valid output:** `true` | Element-wise prefix match. |
| `Path.of("/a/b").startsWith("a")` | **Valid output:** `false` | Absolute path does not start with a relative path. |
| `Path.of("/a/b").endsWith("a/b")` | **Valid output:** `true` | Relative suffix matches trailing name elements. |
| `Path.of("/a/b").endsWith("/b")` | **Valid output:** `false` | `/b` is absolute; element-wise suffix does not match. |
| `Path.of("/a/b").endsWith("b")` | **Valid output:** `true` | Trailing name element matches. |
| `Path.of("/a/../b").equals(Path.of("/b"))` | **Valid output:** `false` | Path equality is syntactic, not normalized/file-system identity. |
| `Path.of("/").toAbsolutePath()` on Unix | **Valid output:** `/` | Already absolute. |
| `Path.of("missing").toRealPath()` | **Runtime Exception** | Checked `NoSuchFileException` (subclass of `IOException`) if handled or declared. |
| `Path.of("x").toRealPath()` without catch/throws | **Compiler Error** | `IOException` is checked. |
| `Path.of("bad\0name")` on Unix | **Runtime Exception** | `InvalidPathException` (unchecked, extends `IllegalArgumentException`). |
| `File f = new File("x"); Path p = f.toPath();` | **Valid** | `File.toPath()` conversion. |
| `Path p = Path.of("x"); File f = p.toFile();` | **Valid** on default provider | `Path.toFile()` conversion. |
| `Path.of("x").exists()` | **Compiler Error** | `Path` has no `exists()` instance method; use `Files.exists(path)`. |
| `Path.of("a/b").resolveSibling("c")` | **Valid output:** `a/c` | Resolves against `getParent()` (`a`). |
| `Path.of("a").resolveSibling("c")` | **Valid output:** `c` | No parent; returns the sibling path argument. |
| `Path.of("a/../../b").normalize()` | **Valid output:** `../b` | Leading `..` cannot be eliminated textually. |
| `Path.of("/a/b").toUri()` | **Valid** | Produces an absolute `file:` URI such as `file:///a/b`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creating Paths and Inspecting Components
```java
import java.nio.file.Path;

public class PathComponentsDemo {
    public static void main(String[] args) {
        Path path = Path.of("/home", "docs", "notes.txt");

        System.out.println(path); // /home/docs/notes.txt
        System.out.println(path.isAbsolute()); // true
        System.out.println(path.getRoot()); // /
        System.out.println(path.getFileName()); // notes.txt
        System.out.println(path.getParent()); // /home/docs
        System.out.println(path.getNameCount()); // 3
        System.out.println(path.getName(0)); // home
        System.out.println(path.subpath(0, 2)); // home/docs

        for (Path part : path) {
            System.out.print(part + "|"); // home|docs|notes.txt|
        }
        System.out.println();

        Path relative = Path.of("docs", "notes.txt");
        System.out.println(relative.getRoot()); // null
        System.out.println(relative.getParent()); // docs
    }
}
// Output:
// /home/docs/notes.txt
// true
// /
// notes.txt
// /home/docs
// 3
// home
// home/docs
// home|docs|notes.txt|
// null
// docs
```

### B. `resolve`, `resolveSibling`, `relativize`, and `normalize`
```java
import java.nio.file.Path;

public class PathOperationsDemo {
    public static void main(String[] args) {
        Path base = Path.of("/app/data");
        System.out.println(base.resolve("users.txt")); // /app/data/users.txt
        System.out.println(base.resolve("/etc/hosts")); // /etc/hosts
        System.out.println(base.resolve("../logs/app.log")); // /app/data/../logs/app.log
        System.out.println(base.resolve("../logs/app.log").normalize()); // /app/logs/app.log
        System.out.println(base.resolveSibling("backup")); // /app/backup

        System.out.println(base.relativize(Path.of("/app/config/settings.txt"))); // ../config/settings.txt
        System.out.println(Path.of("/a").relativize(Path.of("/a/b"))); // b
        System.out.println(Path.of("x/y").relativize(Path.of("x/z"))); // ../z

        try {
            base.relativize(Path.of("relative/path"));
        } catch (IllegalArgumentException e) {
            System.out.println("cannot mix absolute and relative"); // cannot mix absolute and relative
        }
    }
}
// Output:
// /app/data/users.txt
// /etc/hosts
// /app/data/../logs/app.log
// /app/logs/app.log
// /app/backup
// ../config/settings.txt
// b
// ../z
// cannot mix absolute and relative
```

### C. Path Element Comparison and Equality
```java
import java.nio.file.Path;

public class PathComparisonDemo {
    public static void main(String[] args) {
        Path p = Path.of("/a/b");

        System.out.println(p.startsWith("/a")); // true
        System.out.println(p.startsWith("a")); // false
        System.out.println(p.endsWith("b")); // true
        System.out.println(p.endsWith("a/b")); // true
        System.out.println(p.endsWith("/b")); // false

        Path withDotDot = Path.of("/a/../b");
        Path normalized = withDotDot.normalize();
        System.out.println(withDotDot.equals(normalized)); // false
        System.out.println(normalized.equals(Path.of("/b"))); // true
        System.out.println(withDotDot.compareTo(normalized) == 0); // false
    }
}
// Output:
// true
// false
// true
// true
// false
// false
// true
// false
```

### D. Relative, Absolute, and Real Paths
```java
import java.io.File;
import java.net.URI;
import java.nio.file.Files;
import java.nio.file.Path;

public class PathConversionDemo {
    public static void main(String[] args) throws Exception {
        Path relative = Path.of("sub", "file.txt");
        Path absolute = relative.toAbsolutePath();
        System.out.println(absolute.isAbsolute()); // true
        System.out.println(absolute.endsWith("sub/file.txt")); // true

        Path temp = Files.createTempFile("path-demo", ".txt");
        try {
            Path real = temp.toRealPath();
            System.out.println(real.isAbsolute()); // true
            System.out.println(Files.exists(real)); // true
            System.out.println(real.toUri().getScheme()); // file

            File file = temp.toFile();
            System.out.println(file.toPath().equals(temp)); // true

            URI uri = temp.toUri();
            System.out.println(Path.of(uri).equals(temp.toAbsolutePath())); // true
        } finally {
            Files.deleteIfExists(temp);
        }
    }
}
// Output:
// true
// true
// true
// true
// file
// true
// true
```

### E. Syntax Trap: `endsWith` Is Element-Wise
```java
import java.nio.file.Path;

public class EndsWithTrapDemo {
    public static void main(String[] args) {
        Path file = Path.of("/tmp/logs/report.txt");

        // Common mistake: checking a string suffix with a leading separator.
        System.out.println(file.toString().endsWith("/report.txt")); // true
        System.out.println(file.endsWith("/report.txt")); // false

        // Correct element-wise checks:
        System.out.println(file.endsWith("report.txt")); // true
        System.out.println(file.endsWith(Path.of("logs", "report.txt"))); // true
    }
}
// Output:
// true
// false
// true
// true
```
