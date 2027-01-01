# Working with Advanced APIs (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: stream manipulation (`mark`/`reset`, `skip`, `readNBytes`, `transferTo`, `SequenceInputStream`), file attributes and views, directory traversal with `Files.walk`/`walkFileTree`, and searching with `Files.find`/`DirectoryStream`/`PathMatcher`.

---

## 1. Core Concepts & Exam Rules

### A. Manipulating Input Streams
* `InputStream` and `Reader` provide position/skip/copy utilities; some streams support marking a position to return to.
* **Mark/reset:**
  | Method | Behavior |
  | :--- | :--- |
  | `boolean markSupported()` | Whether this stream supports `mark`/`reset`; default `false` in `InputStream`/`Reader`. |
  | `void mark(int readAheadLimit)` | Marks the current position; `readAheadLimit` is the limit on how far ahead the stream should be able to read while preserving the mark. |
  | `void reset()` | Returns to the last marked position; may throw checked `IOException` if no mark is set, the mark is invalid, or marking is unsupported. |
* Support varies:
  * `FileInputStream`, `ObjectInputStream`, and unbuffered base streams do **not** support mark/reset.
  * `BufferedInputStream` and `BufferedReader` support mark/reset.
  * `ByteArrayInputStream` supports mark/reset (and resets to position 0 if never marked).
  * `BufferedReader` supports mark/reset; `BufferedWriter` has no mark/reset.
* `mark`/`reset` can be used to look ahead and return to a position; calling `mark()` after reading and then `reset()` revisits the same bytes/chars if the mark is still valid.
* `BufferedInputStream` keeps a mark buffer; reading beyond the `readAheadLimit`/buffer capacity may invalidate the mark, causing `reset()` to throw checked `IOException`.
* `reset()` on a stream that does not support mark or has no valid mark throws checked `IOException`; handle or declare it.
* **Skip/read helpers:**
  | Method | Behavior |
  | :--- | :--- |
  | `long skip(long n)` | Skips up to `n` bytes/chars; returns actual amount skipped (may be less than requested, for example at EOF). Negative `n` returns `0`. |
  | `void skipNBytes(long n)` (Java 12+) | Skips exactly `n` bytes; throws `EOFException` if EOF is reached first; negative `n` is a no-op. |
  | `byte[] readAllBytes()` (Java 9+) | Reads all remaining bytes until EOF; returns empty array if already at EOF. |
  | `byte[] readNBytes(int len)` (Java 11+) | Reads up to `len` bytes, stopping early at EOF; throws `IllegalArgumentException` if `len` is negative. |
  | `long transferTo(OutputStream out)` (Java 9+) | Reads all bytes and writes them to `out`; returns count; does not close either stream. |
  | `long transferTo(Writer out)` on `Reader` (Java 10+) | Copies all characters to `out`; returns char count; does not close either stream. |
  | `int available()` | Estimate of bytes/chars readable without blocking; **not** an EOF test (`available() == 0` does not mean EOF). |
* `readNBytes(int)` can return fewer than `len` bytes at EOF without throwing; `skipNBytes` throws `EOFException` when it cannot skip the full count.
* `skip(negative)` returns `0`; `skip` beyond EOF returns number of bytes actually available; `skipNBytes` beyond EOF throws checked `EOFException`.
* `transferTo` reads until EOF and flushes/writes to the target; it does not flush/close the output stream for you. It throws checked `IOException`.
* `Reader` implements `Readable`; `Reader.transferTo(Writer)` (Java 10+) is the character version of `InputStream.transferTo`.
* **`SequenceInputStream`:** concatenates input streams:
  * `new SequenceInputStream(InputStream s1, InputStream s2)` reads `s1` then `s2`.
  * `new SequenceInputStream(Enumeration<? extends InputStream> e)` reads each enumerated stream in order.
  * `read()` returns `-1` only after all component streams are exhausted; `close()` closes the sequence and remaining/current streams as appropriate.
* `available()` should not be used to size buffers reliably; wrap with buffering for performance and use `read` loops/`readAllBytes`/`transferTo`.
* Do not use `readAllBytes`/`transferTo` on unbounded/network streams unless you know the size/termination or have a memory bound.

### B. Discovering File Attributes
* `Files.readAttributes(Path path, Class<A> type, LinkOption... options)` reads an attribute view:
  ```java
  BasicFileAttributes attrs = Files.readAttributes(path, BasicFileAttributes.class);
  ```
  * `BasicFileAttributes` methods:
    * `isDirectory()`, `isRegularFile()`, `isSymbolicLink()`, `isOther()`
    * `size()` (`long` bytes)
    * `creationTime()`, `lastModifiedTime()`, `lastAccessTime()` (`FileTime`)
    * `fileKey()` (file-system-specific identity key, may be `null`)
  * `FileTime`: `toInstant()`, `toMillis()`, `from(Instant)`, `fromMillis(long)`; implements `Comparable<FileTime>`.
  * By default, attributes follow symbolic links; pass `LinkOption.NOFOLLOW_LINKS` to read the link itself.
* Attribute views and platform-specific attributes:
  | View / attributes | Meaning / methods |
  | :--- | :--- |
  | `BasicFileAttributeView` | `readAttributes()`, `setTimes(lastModified, lastAccess, create)`; view name `"basic"`. |
  | `PosixFileAttributes` (Unix) | POSIX permissions/owner/group; extends `BasicFileAttributes`; `permissions()`, `owner()`, `group()`. |
  | `PosixFileAttributeView` | `setPermissions`, `setOwner`, `setGroup`, etc. |
  | `DosFileAttributes` (Windows) | `isHidden()`, `isReadOnly()`, `isSystem()`, `isArchive()`; extends `BasicFileAttributes`. |
  | `DosFileAttributeView` | Set DOS attributes. |
  | `UserDefinedFileAttributeView` | Extended/user-defined attributes where supported. |
* POSIX permissions helpers:
  * `PosixFilePermissions.fromString("rw-r-----")` -> `Set<PosixFilePermission>`.
  * `PosixFilePermissions.toString(Set<PosixFilePermission>)` -> `"rw-r-----"`.
  * `Files.getPosixFilePermissions(path, LinkOption...)` / `Files.setPosixFilePermissions(path, perms)`.
  * `PosixFilePermissions.asFileAttribute(perms)` creates a `FileAttribute` for `Files.createFile`/`createDirectory`.
  * POSIX/DOS views are platform-dependent; unsupported view operations can throw unchecked `UnsupportedOperationException` (or `IOException` depending on operation). Check support with `Files.getFileStore(path).supportsFileAttributeView("posix")` or try/catch.
* Generic attribute API:
  * `Files.getAttribute(path, "size", LinkOption...)` and `Files.getAttribute(path, "basic:size")` return `Object`; common basic attributes include `"size"`, `"lastModifiedTime"`, `"creationTime"`, `"lastAccessTime"`, `"isDirectory"`, `"isRegularFile"`, `"isSymbolicLink"`, `"fileKey"`.
  * `Files.setAttribute(path, "basic:lastModifiedTime", fileTime)` sets mutable attributes.
  * `Files.readAttributes(path, "basic:*", LinkOption...)` returns a `Map<String,Object>` of basic attributes.
  * `Files.getFileAttributeView(path, BasicFileAttributeView.class, LinkOption...)` returns a view object or `null` if unsupported; `.readAttributes()` reads attributes.
* Convenience methods:
  * `Files.getLastModifiedTime(path, LinkOption...)`, `Files.setLastModifiedTime(path, FileTime)`.
  * `Files.getOwner(path, LinkOption...)`, `Files.setOwner(path, UserPrincipal)`.
  * `Files.size(path)`, `Files.isDirectory(path, LinkOption...)`, `Files.isRegularFile(path, LinkOption...)`, `Files.isSymbolicLink(path)`, `Files.isHidden(path)`.
* `Files.readAttributes` throws checked `IOException` if the path does not exist/cannot be read; `UnsupportedOperationException` is unchecked for unsupported attribute types.
* Reading attributes once (for example `BasicFileAttributes`) is more efficient/consistent than making several separate `Files.*` calls that can observe changes between calls.
* `LinkOption.NOFOLLOW_LINKS` is especially important for broken symlinks: following them fails, while reading link attributes with NOFOLLOW succeeds.

### C. Traversing a Directory Tree
* `Files.walk`:
  ```java
  Stream<Path> walk(Path start, int maxDepth, FileVisitOption... options)
  Stream<Path> walk(Path start, FileVisitOption... options) // unlimited depth
  ```
  * Lazily traverses a directory tree **depth-first**, including the starting path.
  * `maxDepth` is the maximum directory depth to visit; `0` includes only `start`, `1` includes `start` plus immediate children, etc. Negative `maxDepth` throws unchecked `IllegalArgumentException`.
  * The returned `Stream<Path>` must be closed (try-with-resources); it holds an open directory handle.
  * By default, symbolic links are **not** followed. Pass `FileVisitOption.FOLLOW_LINKS` to follow them.
  * With `FOLLOW_LINKS`, a symbolic-link cycle causes `FileSystemLoopException`; when traversing via `Files.walk` stream terminal operations, I/O failures are wrapped in unchecked `UncheckedIOException`.
  * Traversal order among siblings is not specified; sort/filter results if order matters.
  * I/O errors during stream processing are thrown as `UncheckedIOException`; the initial `Files.walk` call declares checked `IOException` for opening the traversal.
* `Files.find`:
  ```java
  Stream<Path> find(Path start, int maxDepth,
                    BiPredicate<Path, BasicFileAttributes> matcher,
                    FileVisitOption... options)
  ```
  * Walks the tree like `Files.walk` but returns only paths for which `matcher` returns `true`.
  * `matcher` receives each visited `Path` and its `BasicFileAttributes` (read during traversal), avoiding a separate attribute read.
  * Includes `start` if the matcher accepts it; `maxDepth` semantics match `Files.walk`; negative depth throws `IllegalArgumentException`.
  * Defaults to not following symlinks; `FOLLOW_LINKS` enables link following and can cause `UncheckedIOException` wrapping `FileSystemLoopException`.
  * Must close the returned stream; I/O errors during terminal processing are `UncheckedIOException`.
* `Files.walkFileTree`:
  ```java
  Path walkFileTree(Path start, FileVisitor<? super Path> visitor) throws IOException
  Path walkFileTree(Path start, Set<FileVisitOption> options,
                    int maxDepth, FileVisitor<? super Path> visitor) throws IOException
  ```
  * Uses the visitor pattern; declares checked `IOException` directly (not wrapped in `UncheckedIOException`).
  * Default overloads: no `FOLLOW_LINKS`, maximum depth `Integer.MAX_VALUE`.
  * `FileVisitor` methods:
    | Method | Purpose / return |
    | :--- | :--- |
    | `preVisitDirectory(Path dir, BasicFileAttributes attrs)` | Called before directory contents; returns `FileVisitResult`. |
    | `visitFile(Path file, BasicFileAttributes attrs)` | Called for each non-directory file; returns `FileVisitResult`. |
    | `visitFileFailed(Path file, IOException exc)` | Called when a file cannot be visited; returns `FileVisitResult` or throws. |
    | `postVisitDirectory(Path dir, IOException exc)` | Called after directory contents; `exc` is non-null if iteration failed; returns `FileVisitResult`. |
  * `FileVisitResult` enum:
    * `CONTINUE`: continue normal traversal.
    * `TERMINATE`: stop traversal immediately.
    * `SKIP_SUBTREE`: skip remaining entries in the current directory (valid from `preVisitDirectory`).
    * `SKIP_SIBLINGS`: skip remaining siblings in the current directory (valid from directory/file callbacks).
  * `SimpleFileVisitor<T>` implements `FileVisitor` with default behavior:
    * `preVisitDirectory`, `visitFile`, `postVisitDirectory` (no exception) return `CONTINUE`.
    * `visitFileFailed` rethrows the `IOException`.
    * `postVisitDirectory` rethrows a non-null `IOException`; otherwise returns `CONTINUE`.
  * Override only needed callbacks in `SimpleFileVisitor`; call `super` where appropriate.
  * With `FOLLOW_LINKS`, cycles cause `FileSystemLoopException` passed to `visitFileFailed`; with `SimpleFileVisitor` default this propagates as checked `FileSystemLoopException`/`IOException`.
* `Files.newDirectoryStream(Path dir, String glob)`:
  * Returns a `DirectoryStream<Path>` over **direct children only** (not recursive); supports an optional glob pattern.
  * `DirectoryStream` is `Iterable<Path>` and `Closeable`; must be closed with try-with-resources; iterating twice is not supported.
  * Throws `NotDirectoryException`/`IOException` if path is not a directory or cannot be read.
* `FileVisitOption` currently has only `FOLLOW_LINKS`.
* `Files.walk`/`find` include directories and files; filter with `Files.isRegularFile`/`BasicFileAttributes.isRegularFile` as needed.
* Directory traversal is lazy; terminal operations can throw `UncheckedIOException`, so handle/avoid leaking open streams with try-with-resources.
* Do not assume traversal order is alphabetical or stable.

### D. Searching a Directory
* Search options:
  * `Files.find(start, depth, predicate)` — best when filtering by attributes (size/type/timestamps) and names in one pass.
  * `Files.walk(start, depth).filter(...)` — convenient when filtering by path/name or needing arbitrary stream operations.
  * `Files.newDirectoryStream(dir, glob)` — simple, non-recursive listing of direct entries with a glob.
  * `Files.walkFileTree` — custom visitor with full control (skip subtrees, stop early, handle errors).
  * `Files.list(dir).filter(...)` — non-recursive lazy stream of direct entries (must close).
* `PathMatcher`:
  * Create via `FileSystems.getDefault().getPathMatcher("glob:*.java")` or `"regex:..."`.
  * `matcher.matches(path)` tests the **whole path**; it is not a partial `find`.
  * Glob syntax:
    * `*` matches zero or more characters within a single path name component (does not cross `/`).
    * `**` crosses directory boundaries (recursive).
    * `?` matches one character.
    * `[abc]`, `[a-z]`, `[!a-z]` character classes.
    * `{a,b}` alternatives.
    * `\` escapes special characters.
  * `glob:*.java` matches one-name relative paths like `A.java`, not `dir/A.java`; `glob:**/*.java` or `glob:**.java` matches nested paths (and top-level paths for `**`).
  * `DirectoryStream` glob patterns match each direct child's **file name** (not full path), so `Files.newDirectoryStream(dir, "*.java")` finds direct `.java` entries.
* `Files.find` example predicate:
  ```java
  (path, attrs) -> attrs.isRegularFile()
      && attrs.size() > 1024
      && path.getFileName().toString().endsWith(".log")
  ```
* Searching by regular expression:
  ```java
  PathMatcher regex = FileSystems.getDefault()
      .getPathMatcher("regex:.*\\.(java|class)");
  ```
* Searching by file name only: compare `path.getFileName().toString()` or use `PathMatcher` with the appropriate full path/relative path; avoid accidental absolute path matches.
* Symbolic-link handling in searches:
  * Default: symlinks are not followed (the symlink itself may be returned).
  * `FOLLOW_LINKS`: target contents are traversed; guard against cycles (`FileSystemLoopException`) and unexpected access outside the tree.
* Streaming searches should be closed and limited (for example `limit`, `findFirst`) when only a few results are needed.
* Handle checked/unchecked exceptions:
  * `Files.walk`/`find` initial call throws checked `IOException`; terminal processing can throw `UncheckedIOException`.
  * `Files.walkFileTree` throws checked `IOException`/`FileSystemLoopException`.
  * `DirectoryStream` iteration may throw `DirectoryIteratorException` (unchecked, wraps `IOException`) during enhanced-for iteration.
  * `PathMatcher` creation throws unchecked `PatternSyntaxException` for a malformed pattern and `UnsupportedOperationException` for an unrecognized syntax prefix.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `FileInputStream.markSupported()` | **Valid output:** `false` | Raw file byte streams do not support marking. |
| `BufferedInputStream.markSupported()` | **Valid output:** `true` | Buffered byte streams support mark/reset. |
| `ByteArrayInputStream.markSupported()` | **Valid output:** `true` | In-memory byte streams support mark/reset. |
| `BufferedReader.markSupported()` | **Valid output:** `true` | Buffered character readers support mark/reset. |
| `new BufferedInputStream(in).reset()` without prior `mark` | **Runtime Exception** | Checked `IOException: Resetting to invalid mark`. |
| `new FileInputStream(file).reset()` | **Runtime Exception** | Checked `IOException`; mark unsupported. |
| `in.mark(100); read...; in.reset();` on `BufferedInputStream` within valid buffer | **Valid** | Returns to marked position and re-reads. |
| Reading beyond a buffered mark's limit then `reset()` | **May throw `IOException`** | Mark can be invalidated when buffer refills/discards marked data. |
| `ByteArrayInputStream.skip(10)` on `"abc"` | **Valid output:** `3` | Returns actual bytes skipped (EOF reached). |
| `skip(-1)` | **Valid output:** `0` | Negative skip returns 0. |
| `skipNBytes(5)` on stream with 2 bytes | **Runtime Exception** | Checked `EOFException`. |
| `skipNBytes(-1)` | **Valid no-op** | Negative count skips nothing. |
| `readNBytes(3)` on `"ab"` | **Valid output length:** `2` | Reads until EOF without throwing. |
| `readNBytes(-1)` | **Runtime Exception** | Unchecked `IllegalArgumentException` (`len < 0`). |
| `readAllBytes()` on empty stream | **Valid output:** empty `byte[]` | Zero bytes before EOF. |
| `transferTo(out)` | **Valid**; returns byte/char count | Copies to EOF; does not close either stream. |
| `available()` returns `0` | **Not necessarily EOF** | Implementation estimate; may return 0 with bytes still unread. |
| `SequenceInputStream` over `"ab"` and `"cd"` | **Valid output:** `"abcd"` | Reads component streams in order, then `-1`. |
| `Files.walk(dir, 0)` | **Valid**; includes only `dir` | Depth 0 means start path only. |
| `Files.walk(dir, 1)` | **Valid**; includes `dir` and direct children | Depth 1 includes one level below start. |
| `Files.walk(dir, -1)` | **Runtime Exception** | Unchecked `IllegalArgumentException: 'maxDepth' is negative`. |
| `Files.walk(dir, 1, FOLLOW_LINKS)` with a symlink cycle | **Runtime Exception during terminal op** | `UncheckedIOException` wrapping `FileSystemLoopException`. |
| `Files.find(dir, 1, (p, a) -> true)` | **Valid**; includes start path and direct children | Start path is tested against matcher too. |
| `Files.find(dir, -1, predicate)` | **Runtime Exception** | Unchecked `IllegalArgumentException`. |
| Predicate in `Files.find` throws unchecked exception | **Runtime Exception** | Propagates from stream traversal (not wrapped as I/O error). |
| `Files.walkFileTree(start, visitor)` missing/unreadable entry | **Runtime Exception** | Checked `IOException` passed to `visitFileFailed`; `SimpleFileVisitor` rethrows it. |
| `Files.walkFileTree(start, FOLLOW_LINKS_set, maxDepth, visitor)` hits symlink cycle | **Checked `FileSystemLoopException` (via visitFileFailed)** | `SimpleFileVisitor` rethrows it; override `visitFileFailed` to skip/continue. |
| `FileVisitor.preVisitDirectory` returns `SKIP_SUBTREE` | **Valid** | Traversal skips the directory's children; `postVisitDirectory` is not invoked for that directory. |
| `FileVisitor.visitFile` returns `TERMINATE` | **Valid** | Traversal stops after current file. |
| `Files.newDirectoryStream(dir, "*.java")` | **Valid**; direct children only | Glob matches entry file names; not recursive. |
| `Files.newDirectoryStream(filePath)` where path is a file | **Runtime Exception** | Checked `NotDirectoryException`/`IOException`. |
| `DirectoryStream` iteration I/O error | **Unchecked `DirectoryIteratorException`** | Wraps underlying `IOException` during iteration. |
| `Files.readAttributes(missing, BasicFileAttributes.class)` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `Files.readAttributes(link, BasicFileAttributes.class)` (default follows link) | **Reads target attributes** | Symlinks followed unless `NOFOLLOW_LINKS`. |
| `Files.readAttributes(brokenLink, BasicFileAttributes.class)` | **Runtime Exception** | Checked `NoSuchFileException` following missing target. |
| `Files.readAttributes(brokenLink, BasicFileAttributes.class, NOFOLLOW_LINKS)` | **Valid** | Reads link itself; `isSymbolicLink()` true. |
| `Files.readAttributes(path, PosixFileAttributes.class)` on non-POSIX FS | **Runtime Exception** | Unchecked `UnsupportedOperationException` (platform-dependent). |
| `Files.getAttribute(path, "basic:size")` | **Valid** | Returns `Object` (cast/convert to `Long`). |
| `Files.readAttributes(path, "basic:*")` | **Valid** | Returns `Map<String,Object>` of basic attributes. |
| `FileSystems.getDefault().getPathMatcher("glob:*.java").matches(Path.of("dir/A.java"))` | **Valid output:** `false` | `*` does not cross a directory boundary; matches one component only. |
| `glob:**.java` matching `dir/A.java` | **Valid output:** `true` | `**` crosses directories. |
| `getPathMatcher("bogus:pattern")` | **Runtime Exception** | Unchecked `UnsupportedOperationException` for unknown syntax. |
| `getPathMatcher("glob:[")` | **Runtime Exception** | Unchecked `PatternSyntaxException`. |
| Leaving `Files.walk`/`Files.find` stream unclosed | **Resource leak** | Holds directory handles; use try-with-resources. |

---

## 2. Code Snippets & Edge-Case Examples

### A. `mark` and `reset` with `BufferedInputStream`
```java
import java.io.BufferedInputStream;
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.io.InputStream;

public class MarkResetDemo {
    public static void main(String[] args) throws IOException {
        byte[] data = "abcdef".getBytes(StandardCharsets.UTF_8);
        try (InputStream in =
                 new BufferedInputStream(new ByteArrayInputStream(data))) {
            System.out.println(in.markSupported()); // true
            System.out.println((char) in.read()); // a
            in.mark(100);
            System.out.println((char) in.read()); // b
            System.out.println((char) in.read()); // c
            in.reset();
            System.out.println((char) in.read()); // b
            System.out.println((char) in.read()); // c
        }
    }
}
// Output:
// true
// a
// b
// c
// b
// c
```

### B. `skip`, `readNBytes`, and `transferTo`
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

public class StreamHelpersDemo {
    public static void main(String[] args) throws IOException {
        byte[] data = "abcdef".getBytes(StandardCharsets.UTF_8);
        try (ByteArrayInputStream in = new ByteArrayInputStream(data)) {
            System.out.println((char) in.read()); // a
            System.out.println(in.skip(2)); // 2 (skips b, c)
            System.out.println((char) in.read()); // d
            byte[] rest = in.readNBytes(2); // e, f
            System.out.println(new String(rest, StandardCharsets.UTF_8)); // ef
            System.out.println(in.read()); // -1
        }

        try (ByteArrayInputStream in = new ByteArrayInputStream(data)) {
            System.out.println(in.skip(10)); // 6 (all available bytes)
            System.out.println(in.read()); // -1
        }

        ByteArrayOutputStream out = new ByteArrayOutputStream();
        long copied;
        try (ByteArrayInputStream in =
                 new ByteArrayInputStream("hello".getBytes(StandardCharsets.UTF_8))) {
            copied = in.transferTo(out); // does not close out
        }
        System.out.println(copied); // 5
        System.out.println(out.toString(StandardCharsets.UTF_8)); // hello

        try (ByteArrayInputStream in =
                 new ByteArrayInputStream("abc".getBytes(StandardCharsets.UTF_8))) {
            System.out.println(in.readNBytes(10).length); // 3 (stops at EOF)
        }
    }
}
// Output:
// a
// 2
// d
// ef
// -1
// 6
// -1
// 5
// hello
// 3
```

### C. `SequenceInputStream`
```java
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.SequenceInputStream;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;

public class SequenceStreamDemo {
    public static void main(String[] args) throws IOException {
        InputStream first =
            new ByteArrayInputStream("ab".getBytes(StandardCharsets.UTF_8));
        InputStream second =
            new ByteArrayInputStream("cd".getBytes(StandardCharsets.UTF_8));

        try (InputStream combined = new SequenceInputStream(first, second)) {
            byte[] all = combined.readAllBytes();
            System.out.println(new String(all, StandardCharsets.UTF_8)); // abcd
            System.out.println(combined.read()); // -1
        }
    }
}
// Output:
// abcd
// -1
```

### D. `BasicFileAttributes` and Generic Attributes
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.attribute.BasicFileAttributes;
import java.util.Map;

public class FileAttributesDemo {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("attributes-demo", ".txt");
        try {
            Files.writeString(file, "hello");

            BasicFileAttributes attrs =
                Files.readAttributes(file, BasicFileAttributes.class);
            System.out.println(attrs.isRegularFile()); // true
            System.out.println(attrs.isDirectory()); // false
            System.out.println(attrs.isSymbolicLink()); // false
            System.out.println(attrs.size()); // 5
            System.out.println(attrs.lastModifiedTime() != null); // true
            System.out.println(attrs.creationTime() != null); // true

            System.out.println(Files.getAttribute(file, "basic:size")); // 5
            System.out.println(Files.getAttribute(file, "size")); // 5

            Map<String, Object> map =
                Files.readAttributes(file, "basic:*");
            System.out.println(((Long) map.get("size")) == 5L); // true
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// true
// false
// false
// 5
// true
// true
// 5
// 5
// true
```

### E. `Files.walk` and `Files.find`
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class WalkFindDemo {
    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("walk-find-demo");
        Path sub = Files.createDirectory(root.resolve("sub"));
        Files.writeString(root.resolve("root.txt"), "root");
        Files.writeString(root.resolve("ignored.log"), "log");
        Files.writeString(sub.resolve("nested.txt"), "nested");
        try {
            try (Stream<Path> walk = Files.walk(root, 1)) {
                List<String> names = walk
                    .map(p -> root.relativize(p).toString().replace('\\', '/'))
                    .map(n -> n.isEmpty() ? "." : n)
                    .sorted()
                    .collect(Collectors.toList());
                System.out.println(names); // [., ignored.log, root.txt, sub]
            }

            try (Stream<Path> found = Files.find(root, 2,
                    (path, attrs) -> attrs.isRegularFile()
                        && path.getFileName().toString().endsWith(".txt"))) {
                List<String> relative = found
                    .map(p -> root.relativize(p).toString().replace('\\', '/'))
                    .sorted()
                    .collect(Collectors.toList());
                System.out.println(relative); // [root.txt, sub/nested.txt]
            }
        } finally {
            try (Stream<Path> cleanup = Files.walk(root)) {
                cleanup.sorted(Comparator.reverseOrder())
                    .forEach(p -> {
                        try {
                            Files.deleteIfExists(p);
                        } catch (IOException e) {
                            throw new java.io.UncheckedIOException(e);
                        }
                    });
            }
        }
    }
}
// Output:
// [., ignored.log, root.txt, sub]
// [root.txt, sub/nested.txt]
```

### F. `walkFileTree` with `SimpleFileVisitor`
```java
import java.io.IOException;
import java.nio.file.FileVisitResult;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.SimpleFileVisitor;
import java.nio.file.attribute.BasicFileAttributes;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.atomic.AtomicInteger;

public class WalkFileTreeDemo {
    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("visitor-demo");
        Path sub = Files.createDirectory(root.resolve("sub"));
        Files.writeString(root.resolve("one.txt"), "1");
        Files.writeString(sub.resolve("Two.java"), "class Two {}");
        try {
            AtomicInteger dirs = new AtomicInteger();
            AtomicInteger files = new AtomicInteger();
            List<String> javaFiles = new ArrayList<>();

            Files.walkFileTree(root, new SimpleFileVisitor<Path>() {
                @Override
                public FileVisitResult preVisitDirectory(Path dir,
                        BasicFileAttributes attrs) {
                    dirs.incrementAndGet();
                    return FileVisitResult.CONTINUE;
                }

                @Override
                public FileVisitResult visitFile(Path file,
                        BasicFileAttributes attrs) {
                    files.incrementAndGet();
                    if (file.getFileName().toString().endsWith(".java")) {
                        javaFiles.add(file.getFileName().toString());
                    }
                    return FileVisitResult.CONTINUE;
                }
            });

            Collections.sort(javaFiles);
            System.out.println(dirs.get()); // 2 (root and sub)
            System.out.println(files.get()); // 2
            System.out.println(javaFiles); // [Two.java]
        } finally {
            Files.deleteIfExists(sub.resolve("Two.java"));
            Files.deleteIfExists(root.resolve("one.txt"));
            Files.deleteIfExists(sub);
            Files.deleteIfExists(root);
        }
    }
}
// Output:
// 2
// 2
// [Two.java]
```

### G. Searching with `DirectoryStream` and `PathMatcher`
```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.FileSystems;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.PathMatcher;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class SearchDemo {
    public static void main(String[] args) throws IOException {
        Path root = Files.createTempDirectory("search-demo");
        Path sub = Files.createDirectory(root.resolve("sub"));
        Files.writeString(root.resolve("A.java"), "");
        Files.writeString(root.resolve("B.txt"), "");
        Files.writeString(sub.resolve("C.java"), "");
        try {
            List<String> directJava = new ArrayList<>();
            try (DirectoryStream<Path> stream =
                     Files.newDirectoryStream(root, "*.java")) {
                for (Path entry : stream) {
                    directJava.add(entry.getFileName().toString());
                }
            }
            Collections.sort(directJava);
            System.out.println(directJava); // [A.java] (not sub/C.java)

            PathMatcher glob = FileSystems.getDefault()
                .getPathMatcher("glob:**.java");
            PathMatcher regex = FileSystems.getDefault()
                .getPathMatcher("regex:.*\\.txt");

            System.out.println(glob.matches(Path.of("src/Main.java"))); // true
            System.out.println(glob.matches(Path.of("src/Main.txt"))); // false
            System.out.println(regex.matches(Path.of("notes.txt"))); // true
            System.out.println(glob.matches(root.resolve("A.java"))); // true
        } finally {
            Files.deleteIfExists(sub.resolve("C.java"));
            Files.deleteIfExists(root.resolve("A.java"));
            Files.deleteIfExists(root.resolve("B.txt"));
            Files.deleteIfExists(sub);
            Files.deleteIfExists(root);
        }
    }
}
// Output:
// [A.java]
// true
// false
// true
// true
```
