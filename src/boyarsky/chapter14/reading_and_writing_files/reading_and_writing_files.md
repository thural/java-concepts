# Reading and Writing Files (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: `Files` convenience read/write methods, `BufferedReader`/`BufferedWriter`, `Files.lines`, stream copying, open options (`CREATE`, `APPEND`, `TRUNCATE_EXISTING`, `CREATE_NEW`), encoding, and resource management.

---

## 1. Core Concepts & Exam Rules

### A. Using I/O Streams with Files
* `Files.newInputStream(Path, OpenOption...)` returns an `InputStream`; default opens for reading.
* `Files.newOutputStream(Path, OpenOption...)` returns an `OutputStream`; with no options it creates/truncates the file (default `CREATE`, `TRUNCATE_EXISTING`, `WRITE`).
* `Files.newBufferedReader(Path)` / `newBufferedReader(Path, Charset)` returns a `BufferedReader` (default UTF-8).
* `Files.newBufferedWriter(Path)` / `newBufferedWriter(Path, Charset, OpenOption...)` / `newBufferedWriter(Path, OpenOption...)` returns a `BufferedWriter` (default UTF-8; default options create/truncate/write).
* These `Files.new...` methods throw checked `IOException` (for example `NoSuchFileException` when reading a missing file).
* Always close streams returned by `Files.new...`; try-with-resources is standard:
  ```java
  try (BufferedReader reader = Files.newBufferedReader(path)) {
      ...
  }
  ```
* Wrapping a file stream with buffering reduces I/O calls:
  ```java
  try (BufferedReader reader = new BufferedReader(
           new InputStreamReader(Files.newInputStream(path), StandardCharsets.UTF_8))) { ... }
  ```
  `Files.newBufferedReader` is simpler and uses UTF-8 by default.
* `Files.newInputStream` and `Files.newOutputStream` return byte streams; `Files.newBufferedReader`/`newBufferedWriter` return character streams.
* `Files.newInputStream` throws `NoSuchFileException`/`IOException` for a missing file; `FileInputStream` throws `FileNotFoundException`. Both are checked.

### B. Enhancing with `Files`
* `Files` offers one-step methods for whole-file reads/writes:
  | Method | Behavior |
  | :--- | :--- |
  | `Files.readAllBytes(Path)` | Reads all bytes into a `byte[]`. |
  | `Files.readString(Path)` / `readString(Path, Charset)` | Reads entire file into a `String`; no-arg uses UTF-8. |
  | `Files.readAllLines(Path)` / `readAllLines(Path, Charset)` | Reads all lines into a `List<String>`; no-arg uses UTF-8; line terminators removed. |
  | `Files.write(Path, byte[], OpenOption...)` | Writes bytes; default creates/truncates. |
  | `Files.write(Path, Iterable<? extends CharSequence>, OpenOption...)` / with `Charset` | Writes each line followed by the platform line separator; default UTF-8 when no charset. |
  | `Files.writeString(Path, CharSequence, OpenOption...)` / with `Charset` | Writes a character sequence; default UTF-8; does **not** add a trailing newline. |
  | `Files.lines(Path)` / `lines(Path, Charset)` | Returns a lazy `Stream<String>` of lines; default UTF-8; close the stream. |
  | `Files.copy(InputStream, Path, CopyOption...)` | Copies all bytes from a stream into a file; returns bytes copied; does not close input stream. |
  | `Files.copy(Path, OutputStream)` | Copies all file bytes to a stream; returns bytes copied; does not close output stream. |
* Default options for `Files.write`/`writeString` with no explicit options: create the file if absent, truncate an existing file, and open for writing.
* `Files.readString`/`readAllLines`/`lines` read the **entire** content (lines lazily in the case of `lines`); `readAllBytes`/`readAllLines`/`readString` load into memory.
* `Files.readString` preserves line endings; `readAllLines` and `Files.lines` strip line terminators and return logical lines.
* `Files.lines` reads lazily and may throw `UncheckedIOException` when the stream is consumed if an I/O error occurs; the `Files.lines` call itself declares `IOException`.
* Empty file: `readAllLines` returns an empty list; `readString` returns `""`; `readAllBytes` returns an empty array; `lines` produces an empty stream.
* Missing file: whole-file read methods throw checked `NoSuchFileException` (an `IOException`); `Files.lines` throws it when creating the stream.
* `Files.write`/`writeString`/`newOutputStream` do not create missing parent directories; parent must exist or an `IOException` occurs.
* `Files.write` to a directory path throws checked `IOException` (often `IOException` "Is a directory" or `FileSystemException`); not a valid write target.

### C. `Files` Open Options
* `StandardOpenOption` values:
  | Option | Meaning |
  | :--- | :--- |
  | `READ` | Open for reading. |
  | `WRITE` | Open for writing. |
  | `APPEND` | Append to existing file; cannot be combined with `TRUNCATE_EXISTING` (throws `IllegalArgumentException`). |
  | `TRUNCATE_EXISTING` | Truncate existing file to size 0. |
  | `CREATE` | Create file if it does not exist. |
  | `CREATE_NEW` | Create new file; fail with `FileAlreadyExistsException` if it exists. |
  | `DELETE_ON_CLOSE` | Delete file when stream is closed. |
  | `SPARSE` | Hint for sparse files. |
  | `SYNC` / `DSYNC` | Require data/metadata updates to be written synchronously. |
* Default open behavior for `Files.newOutputStream`/`write`/`writeString` (no options): create/truncate/write.
* `APPEND` preserves existing bytes and adds new content at the end. When options are explicitly supplied, defaults such as `CREATE` are not added automatically: `APPEND` alone fails with `NoSuchFileException` on a missing file, so include `CREATE` if the file may not exist; `TRUNCATE_EXISTING` alone likewise requires an existing file.
* `CREATE_NEW` fails on an existing target with checked `FileAlreadyExistsException`; use it for atomic "create only if absent" behavior.
* `TRUNCATE_EXISTING` without `APPEND` replaces prior file contents.
* `APPEND` with `TRUNCATE_EXISTING` throws unchecked `IllegalArgumentException` because the combination is contradictory.
* `READ` and `WRITE` can be combined for open modes; invalid combinations may throw `IllegalArgumentException` or `UnsupportedOperationException`.
* `Files.write` with `Iterable` writes each element followed by the **platform line separator**; an empty iterable creates/truncates to an empty file.
* `Files.writeString` writes characters exactly; if you need a newline, include `\n`/`%n`/`System.lineSeparator()` yourself.
* `Files.newBufferedWriter` with `APPEND` appends to existing content; with no options creates/truncates.

### D. Combining with `newBufferedReader()` and `newBufferedWriter()`
* `Files.newBufferedReader(path)` uses UTF-8 and default read options; it returns a `BufferedReader` supporting `readLine()`, `lines()`, `mark`/`reset`.
* `Files.newBufferedWriter(path, options...)` uses UTF-8 and default write options; returns a `BufferedWriter` with `write`, `newLine`, `flush`, `close`.
* `BufferedReader.readLine()`:
  * Returns the line without its terminator, or `null` at EOF.
  * Recognizes `\n`, `\r`, and `\r\n`.
  * Throws checked `IOException`.
* `Files.lines(path)` is equivalent to a `BufferedReader` line stream but lazily; both must be closed.
* `BufferedWriter.newLine()` writes the platform line separator; `write("\n")` writes exactly a newline character.
* `BufferedWriter` buffers; call `flush()` or `close()` to ensure data reaches the file. Try-with-resources closes (and flushes) automatically.
* `PrintWriter` can wrap a `BufferedWriter` for formatted output:
  ```java
  try (PrintWriter pw = new PrintWriter(Files.newBufferedWriter(path))) {
      pw.printf("count=%d%n", 3);
  }
  ```
  `PrintWriter` itself does not throw checked `IOException` on print calls; check `checkError()` if needed, and close it.
* `BufferedReader`/`BufferedWriter` can be layered over `FileReader`/`FileWriter` or `InputStreamReader`/`OutputStreamWriter`; explicit charset overloads avoid platform-default surprises.
* `Files.lines` and `BufferedReader.lines` return streams that must be closed; use try-with-resources for the stream (`try (Stream<String> lines = Files.lines(path))`).

### E. Reviewing Common Read and Write Methods
* Reading:
  * Byte-oriented: `InputStream.read()`, `read(byte[])`, `readAllBytes()`, `readNBytes(int)`, `Files.readAllBytes`.
  * Character-oriented: `Reader.read()`, `BufferedReader.readLine()`, `Files.readString`, `Files.readAllLines`, `Files.lines`, `BufferedReader.lines()`.
  * Whole-file convenience: `Files.readString`/`readAllBytes`/`readAllLines`; streaming: `Files.newBufferedReader`/`lines`.
* Writing:
  * Byte-oriented: `OutputStream.write(int/byte[])`, `Files.write(Path, byte[])`, `Files.newOutputStream`.
  * Character-oriented: `Writer.write(...)`, `BufferedWriter.write/newLine`, `PrintWriter.print/println/printf`, `Files.writeString`, `Files.write(Path, Iterable<CharSequence>, ...)`.
* `read()` returns `int` (char/byte or `-1`); `readLine()` returns `String` or `null`.
* `Writer.write(int)` writes a character; `OutputStream.write(int)` writes a byte.
* `readAllBytes`/`readNBytes`/`readString`/`readAllLines` are convenient but load all content into memory; use streaming readers/lines for large files.
* `Files.lines` is lazy and works well with stream pipelines (filter/map/limit) but the stream must be closed.
* `Files.mismatch`/`Files.copy` can compare/copy file contents without manually reading bytes.
* Reading and writing the same file requires care: truncating a file before reading loses data; read first or use temporary file and `Files.move` with `REPLACE_EXISTING`.
* `IOException` is checked on all `Files` read/write methods; wrap in try-with-resources and handle/propagate.
* Character encoding mismatch can produce `MalformedInputException` (decoding invalid bytes) or `UnmappableCharacterException` (encoding unsupported chars), both subclasses of `CharacterCodingException`/`IOException`.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Files.readString(missingPath)` | **Runtime Exception** | Checked `NoSuchFileException` (subclass of `IOException`). |
| `Files.readString(path)` without catch/throws | **Compiler Error** | Unreported checked `IOException`. |
| `Files.writeString(path, "abc")` when file exists | **Valid** | Default options truncate/replace existing content. |
| `Files.writeString(path, "abc", UTF_8, APPEND)` on existing `"x"` | **Valid output file:** `"xabc"` | `APPEND` preserves existing content. |
| `Files.writeString(path, "abc", UTF_8, CREATE_NEW)` when file exists | **Runtime Exception** | Checked `FileAlreadyExistsException`. |
| `Files.write(path, List.of("a", "b"))` | **File content:** `a` + platform newline + `b` + platform newline | `Iterable` overload adds a line separator after each element. |
| `Files.writeString(path, "a\nb")` | **File content:** exactly `a\nb` (no added newline) | `writeString` writes the sequence as-is. |
| `Files.readAllLines(path)` on file `"a\nb\n"` | **Valid output:** `[a, b]` | Line terminators stripped; one element per line. |
| `Files.readAllLines(path)` on empty file | **Valid output:** empty list | Zero lines. |
| `Files.readAllLines(path)` on a directory | **Runtime Exception** | Checked `IOException` (implementation-specific message, often "Is a directory"). |
| `Files.lines(path)` consumed with terminal operation without closing | **Potential resource leak** | Stream holds an open file handle; try-with-resources required. |
| `Files.lines(dir)` consumed by a terminal operation | **Runtime Exception** | Unchecked `UncheckedIOException` wrapping `IOException: Is a directory` (the stream is lazy). |
| `Files.lines(path)` has invalid UTF-8 bytes | **Runtime Exception** | `UncheckedIOException` wrapping `MalformedInputException` during stream consumption. |
| `Files.readString(path)` has invalid UTF-8 bytes | **Runtime Exception** | Checked `MalformedInputException` (`IOException`). |
| `Files.newBufferedReader(missingPath)` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `BufferedReader.readLine()` at EOF | **Valid output:** `null` | EOF sentinel for lines. |
| `BufferedWriter.write("abc")` then exit without close/flush | **Output may be incomplete** | Buffered characters may not reach destination. |
| `Files.newBufferedWriter(path, APPEND)` then write `"x"` | **Valid** | Appends to existing file without truncating. |
| `Files.newBufferedWriter(path, TRUNCATE_EXISTING)` then write `"x"` | **Valid** | Existing contents replaced. |
| `Files.writeString(path, "x", APPEND, TRUNCATE_EXISTING)` | **Runtime Exception** | Unchecked `IllegalArgumentException`; contradictory options. |
| `Files.writeString(path, "x", READ)` | **Runtime Exception** | Unchecked `IllegalArgumentException: READ not allowed`. |
| `Files.writeString(missing, "x", APPEND)` | **Runtime Exception** | Checked `NoSuchFileException`; `APPEND` alone does not create a missing file. |
| `Files.writeString(missingParent.resolve("x"), "x")` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`; parent directories are not created. |
| `Files.readAllLines(path, StandardCharsets.ISO_8859_1)` on UTF-8 bytes | **Valid; may decode unexpectedly** | No exception for arbitrary Latin-1 bytes, but text may be wrong. |
| `Files.copy(inputStream, path)` | **Valid** | Copies bytes; returns `long` count; does not close the input stream. |
| `Files.copy(path, outputStream)` | **Valid** | Copies bytes; returns `long` count; does not close the output stream. |
| `new PrintWriter(Files.newBufferedWriter(path))` with `printf` | **Valid** | Formatted writing; close writer to flush. |
| `Files.readAllLines(path)` modifying returned list | **Implementation-specific** | Do not rely on mutability or immutability of returned list. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Whole-File Read/Write with `Files`
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public class FilesReadWriteDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("files-rw-demo");
        try {
            Path textFile = dir.resolve("text.txt");
            Files.writeString(textFile, "alpha\nbeta\n");
            System.out.print(Files.readString(textFile)); // alpha\nbeta\n
            System.out.println(Files.readAllLines(textFile)); // [alpha, beta]
            System.out.println(Files.readAllBytes(textFile).length); // 11

            Path utf8File = dir.resolve("utf8.txt");
            String unicode = "café";
            Files.writeString(utf8File, unicode, StandardCharsets.UTF_8);
            System.out.println(Files.readString(utf8File, StandardCharsets.UTF_8)); // café

            Path listFile = dir.resolve("list.txt");
            Files.write(listFile, List.of("one", "two"), StandardCharsets.UTF_8);
            System.out.println(Files.readAllLines(listFile)); // [one, two]
            System.out.println(Files.readAllLines(listFile).size()); // 2
        } finally {
            Files.deleteIfExists(dir.resolve("text.txt"));
            Files.deleteIfExists(dir.resolve("utf8.txt"));
            Files.deleteIfExists(dir.resolve("list.txt"));
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// alpha
// beta
// [alpha, beta]
// 11
// café
// [one, two]
// 2
```

### B. Streaming with `newBufferedReader` and `newBufferedWriter`
```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class BufferedFileDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("buffered-file-demo");
        Path file = dir.resolve("lines.txt");
        try {
            try (BufferedWriter writer = Files.newBufferedWriter(file)) {
                writer.write("first");
                writer.newLine();
                writer.write("second");
                writer.newLine();
            } // closed/flushed here

            try (BufferedReader reader = Files.newBufferedReader(file)) {
                String line;
                int count = 0;
                while ((line = reader.readLine()) != null) {
                    count++;
                    System.out.println(count + ": " + line);
                }
            }
            System.out.println(Files.readAllLines(file).size()); // 2
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// 1: first
// 2: second
// 2
```

### C. Lazy `Files.lines` Stream
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class FilesLinesDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("files-lines-demo");
        Path file = dir.resolve("data.txt");
        try {
            Files.write(file, List.of("apple", "banana", "apricot", "berry"));

            try (Stream<String> lines = Files.lines(file)) {
                List<String> result = lines
                    .filter(line -> line.startsWith("ap"))
                    .map(String::toUpperCase)
                    .collect(Collectors.toList());
                System.out.println(result); // [APPLE, APRICOT]
            }
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// [APPLE, APRICOT]
```

### D. `APPEND`, `CREATE_NEW`, and Option Trap
```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class OpenOptionsDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("open-options-demo");
        Path file = dir.resolve("data.txt");
        try {
            Files.writeString(file, "one", StandardCharsets.UTF_8,
                StandardOpenOption.CREATE_NEW);
            System.out.println(Files.readString(file)); // one

            try {
                Files.writeString(file, "two", StandardCharsets.UTF_8,
                    StandardOpenOption.CREATE_NEW);
            } catch (FileAlreadyExistsException e) {
                System.out.println("already exists"); // already exists
            }

            Files.writeString(file, "three", StandardCharsets.UTF_8,
                StandardOpenOption.APPEND);
            System.out.println(Files.readString(file)); // onethree

            Files.writeString(file, "four", StandardCharsets.UTF_8,
                StandardOpenOption.TRUNCATE_EXISTING);
            System.out.println(Files.readString(file)); // four

            try {
                Files.writeString(file, "x", StandardCharsets.UTF_8,
                    StandardOpenOption.APPEND,
                    StandardOpenOption.TRUNCATE_EXISTING);
            } catch (IllegalArgumentException e) {
                System.out.println("bad option combo"); // bad option combo
            }
        } finally {
            Files.deleteIfExists(file);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// one
// already exists
// onethree
// four
// bad option combo
```

### E. Copying Between Files and Streams
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class StreamCopyDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Files.createTempDirectory("stream-copy-demo");
        Path source = dir.resolve("source.txt");
        Path target = dir.resolve("target.txt");
        try {
            Files.writeString(source, "copied");

            ByteArrayOutputStream out = new ByteArrayOutputStream();
            long toStream = Files.copy(source, out); // does not close out
            System.out.println(toStream); // 6
            System.out.println(out.toString(StandardCharsets.UTF_8)); // copied

            long toFile = Files.copy(
                new ByteArrayInputStream(out.toByteArray()), target);
            System.out.println(toFile); // 6
            System.out.println(Files.readString(target)); // copied
            out.close();
        } finally {
            Files.deleteIfExists(source);
            Files.deleteIfExists(target);
            Files.deleteIfExists(dir);
        }
    }
}
// Output:
// 6
// copied
// 6
// copied
```

### F. Encoding Failure on Read
```java
import java.io.IOException;
import java.nio.charset.MalformedInputException;
import java.nio.file.Files;
import java.nio.file.Path;

public class MalformedInputDemo {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("malformed-demo", ".bin");
        try {
            Files.write(file, new byte[] { (byte) 0xFF, (byte) 0xFE });
            try {
                Files.readString(file); // bytes are not valid UTF-8
            } catch (MalformedInputException e) {
                System.out.println("not valid UTF-8"); // not valid UTF-8
            }
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// not valid UTF-8
```
