# Introducing I/O Streams (OCP Java SE 21 | 1Z0-830)

**Chapter 14: I/O** | Scope: byte vs. character streams, `java.io` class hierarchy, input/output stream and reader/writer methods, buffering, `PrintStream`/`PrintWriter`, `System.in`/`out`/`err`, charset bridges, and resource closing.

---

## 1. Core Concepts & Exam Rules

### A. Understanding I/O Stream Fundamentals
* An **I/O stream** is an ordered sequence of data moving from a source to a destination:
  * **Input stream:** data flows **into** the program (read from source).
  * **Output stream:** data flows **out of** the program (write to destination).
* Data sources/destinations include files, byte arrays, strings, pipes, network connections, and the console.
* Two basic data models:
  * **Byte streams** (`InputStream`/`OutputStream`): raw 8-bit bytes; suitable for binary data and any file.
  * **Character streams** (`Reader`/`Writer`): 16-bit Unicode characters; suitable for text and handle character encoding.
* All four abstract base classes are in `java.io`:
  | Direction | Byte stream | Character stream |
  | :--- | :--- | :--- |
  | Input | `InputStream` | `Reader` |
  | Output | `OutputStream` | `Writer` |
* Streams are **sequential**: data is read/written in order; you cannot seek backward in a basic stream.
* Streams are generally **single-use** and hold OS resources; close them when finished, preferably with try-with-resources.
* Most stream methods throw checked `IOException`; `PrintStream`/`PrintWriter` print/format methods do not declare checked `IOException` (they record errors internally).
* A stream can be wrapped by higher-level streams (buffered, data, object, character-conversion) to add behavior.
* `flush()` pushes buffered output to the destination; `close()` typically flushes and releases resources.

### B. Learning I/O Stream Nomenclature
* Class names reveal direction and role:
  * Ends with `InputStream` or `Reader` -> **input** (read).
  * Ends with `OutputStream` or `Writer` -> **output** (write).
  * Ends with `Stream` -> byte stream; ends with `Reader`/`Writer` -> character stream.
  * Prefixes like `Buffered`, `File`, `ByteArray`, `String`, `Object`, `Data`, `Print`, `Piped`, `Filter`, `LineNumber`, `Pushback` describe the source/destination or added functionality.
* Abstract base classes:
  * `InputStream`, `OutputStream`, `Reader`, `Writer`.
* Common concrete byte streams:
  | Stream | Purpose |
  | :--- | :--- |
  | `FileInputStream` / `FileOutputStream` | Read/write bytes in a file. |
  | `ByteArrayInputStream` / `ByteArrayOutputStream` | Read from/write to an in-memory byte array. |
  | `BufferedInputStream` / `BufferedOutputStream` | Add buffering around another byte stream. |
  | `DataInputStream` / `DataOutputStream` | Read/write primitive Java types and strings in binary format. |
  | `ObjectInputStream` / `ObjectOutputStream` | Serialize/deserialize objects (later section). |
  | `PrintStream` | Convenience printing to an output stream (`System.out`, `System.err`). |
  | `FilterInputStream` / `FilterOutputStream` | Base classes for wrapping/decorating streams. |
  | `PipedInputStream` / `PipedOutputStream` | Connect input/output streams between threads. |
  | `SequenceInputStream` | Concatenate multiple input streams. |
* Common concrete character streams:
  | Stream | Purpose |
  | :--- | :--- |
  | `FileReader` / `FileWriter` | Read/write characters in a file. |
  | `StringReader` / `StringWriter` | Read from/write to a `String`/in-memory string buffer. |
  | `CharArrayReader` / `CharArrayWriter` | Read from/write to a `char[]`. |
  | `BufferedReader` / `BufferedWriter` | Add buffering and line-oriented reading/writing. |
  | `InputStreamReader` / `OutputStreamWriter` | Bridge byte streams to character streams using a `Charset`. |
  | `PrintWriter` | Convenience printing to a `Writer`/`OutputStream`/file. |
  | `FilterReader` / `FilterWriter` | Base classes for wrapping character streams. |
  | `PipedReader` / `PipedWriter` | Connect character streams between threads. |
* `System` streams:
  * `System.in` is an `InputStream`.
  * `System.out` and `System.err` are `PrintStream` objects.
* `InputStreamReader` decodes bytes to chars; `OutputStreamWriter` encodes chars to bytes. `FileReader`/`FileWriter` are convenience character streams that use the default charset or a supplied `Charset`.
* `FileReader`/`FileWriter` operate on characters; `FileInputStream`/`FileOutputStream` operate on bytes. Buffering works with either family.

### C. Byte Stream Methods
* `InputStream` key methods:
  | Method | Behavior |
  | :--- | :--- |
  | `int read()` | Reads one byte; returns `0..255` or `-1` at EOF. Declares `IOException`. |
  | `int read(byte[] b)` | Reads up to `b.length` bytes into `b`; returns number read or `-1` at EOF. |
  | `int read(byte[] b, int off, int len)` | Reads up to `len` bytes starting at `off`. |
  | `byte[] readAllBytes()` | Reads all remaining bytes until EOF (Java 9+). |
  | `byte[] readNBytes(int len)` | Reads up to `len` bytes, stopping at EOF if fewer. |
  | `long skip(long n)` | Skips up to `n` bytes; returns actual bytes skipped. |
  | `int available()` | Estimated bytes readable without blocking; not a reliable EOF check. |
  | `boolean markSupported()` | Whether `mark`/`reset` are supported. |
  | `void mark(int readAheadLimit)` | Marks current position if supported. |
  | `void reset()` | Returns to marked position if supported; may throw `IOException`. |
  | `long transferTo(OutputStream out)` | Copies all bytes to `out`; returns bytes transferred (Java 9+). |
  | `void close()` | Releases the stream. |
* `OutputStream` key methods:
  | Method | Behavior |
  | :--- | :--- |
  | `void write(int b)` | Writes the low 8 bits of `b`. |
  | `void write(byte[] b)` | Writes all bytes in `b`. |
  | `void write(byte[] b, int off, int len)` | Writes `len` bytes starting at `off`. |
  | `void flush()` | Flushes buffered output. |
  | `void close()` | Flushes and releases resources. |
* `read()` returns an `int`, not a `byte`, so it can return `-1` distinctly from byte value `255`.
* `read(byte[])` is not guaranteed to fill the array; it may return fewer bytes than requested. Loop until `-1` for all data, or use `readAllBytes`/`readNBytes`/`transferTo`.
* `write(int)` on `OutputStream` writes only the low 8 bits (a byte); it does not write an `int` primitive as four bytes (use `DataOutputStream.writeInt` for that).
* `ByteArrayInputStream`/`ByteArrayOutputStream` are in-memory byte streams:
  * `ByteArrayInputStream(byte[] buf)` reads from the supplied array; supports `mark`/`reset`.
  * `ByteArrayOutputStream()` captures written bytes; `toByteArray()`, `size()`, `toString()`, `toString(Charset)`, `writeTo(OutputStream)`.
  * Closing byte-array streams has no effect on the array and is optional but harmless.
* `BufferedInputStream`/`BufferedOutputStream` wrap another byte stream and reduce system calls; `BufferedInputStream` supports `mark`/`reset`; `FileInputStream` does not.
* `DataInputStream`/`DataOutputStream` methods (`writeInt`, `readInt`, `writeUTF`, `readUTF`, etc.) use binary format and must be read in the same order/format they were written.

### D. Character Stream Methods
* `Reader` key methods:
  | Method | Behavior |
  | :--- | :--- |
  | `int read()` | Reads one character; returns `0..65535` or `-1` at EOF. |
  | `int read(char[] cbuf)` | Reads up to `cbuf.length` characters; returns count or `-1`. |
  | `int read(char[] cbuf, int off, int len)` | Reads up to `len` characters into `cbuf` at `off`. |
  | `long skip(long n)` | Skips characters; returns actual skipped count. |
  | `boolean ready()` | Whether characters are ready to be read without blocking. |
  | `long transferTo(Writer out)` | Copies all characters to `out`; returns chars transferred (Java 10+). |
  | `void close()` | Releases the reader. |
* `Writer` key methods:
  | Method | Behavior |
  | :--- | :--- |
  | `void write(int c)` | Writes the low 16 bits as a character. |
  | `void write(char[] cbuf)` | Writes all characters in the array. |
  | `void write(char[] cbuf, int off, int len)` | Writes `len` chars starting at `off`. |
  | `void write(String str)` | Writes a string. |
  | `void write(String str, int off, int len)` | Writes a substring of `str`. |
  | `Writer append(CharSequence csq)` | Appends a `CharSequence` (writes `"null"` for `null`); returns `this`. |
  | `void flush()` / `void close()` | Flush/close the writer. |
* `Reader.read()` returns an `int` (`-1` at EOF); `Writer.write(int)` writes a `char` value, not a byte.
* `BufferedReader`:
  * Wraps another `Reader`; buffers characters and supports `mark`/`reset`.
  * `String readLine()` reads a line without line terminator; returns `null` at EOF.
  * `Stream<String> lines()` returns a lazy stream of lines; close the stream with try-with-resources.
  * `readLine()` recognizes `\n`, `\r`, and `\r\n` as line terminators.
* `BufferedWriter`:
  * Wraps another `Writer`; `newLine()` writes the platform line separator; `flush()` pushes buffered data.
  * `close()` flushes automatically before closing.
* `InputStreamReader(InputStream, Charset)` and `OutputStreamWriter(OutputStream, Charset)` bridge bytes and chars; use explicit charsets when encoding matters (for example `StandardCharsets.UTF_8`).
* `StringReader`/`StringWriter` are in-memory character streams useful for testing and snippet examples; `StringWriter.toString()` returns accumulated characters.
* `PrintWriter` and `PrintStream`:
  * `PrintStream` is a byte output stream with convenience `print`/`println`/`printf`/`format` methods; `PrintWriter` is the character-writer counterpart.
  * Both provide `print`, `println`, `printf`, `format`, `write`; `PrintWriter.println` uses platform line separator.
  * `printf`/`format` use `Formatter` syntax; `%n` emits platform line separator; mismatched format/argument throws unchecked `IllegalFormatException`.
  * Their print methods do **not** declare `IOException`; errors are captured internally and can be tested with `checkError()`.
  * Constructors for file targets may throw `FileNotFoundException`.
  * Auto-flush: `new PrintWriter(writerOrStream, true)` flushes on `println`, `printf`, `format` (not every `print`/`write`). `new PrintStream(out, true)` flushes on newline/`println` and formatted/string writes (not every `write(int)`); `System.out` is auto-flushing. Call `flush()`/`close()` when output must be immediate.
* `FileReader(Path, Charset)` and `FileWriter(Path, Charset, OpenOption...)` (Java 11+) allow explicit charset/options; older constructors use default charset and append/truncate behavior.
* `FileWriter(file, true)` / `FileOutputStream(file, true)` append; without `true` they create/truncate.
* `FileReader`/`FileInputStream` throw `FileNotFoundException` (checked, subclass of `IOException`) if the file does not exist.
* Closing a wrapping stream closes the underlying stream; closing the same stream twice is generally harmless (`close` is idempotent in standard implementations).
* Do **not** close `System.in`, `System.out`, or `System.err` accidentally: they are shared JVM streams; closing a wrapper around `System.out` closes the underlying standard stream (see Interacting with Users).

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `InputStream.read()` at EOF | **Valid output:** `-1` | EOF sentinel; not an exception. |
| `Reader.read()` at EOF | **Valid output:** `-1` | EOF sentinel. |
| `BufferedReader.readLine()` at EOF | **Valid output:** `null` | EOF sentinel for line reading. |
| `BufferedReader.readLine()` on line `"abc\n"` | **Valid output:** `"abc"` | Line terminator is stripped. |
| `OutputStream.write(256)` | Writes byte `0` | Low 8 bits of the int are written. |
| `Writer.write(65)` | Writes character `'A'` | Low 16 bits as char. |
| Assigning `FileInputStream` to `Reader` | **Compiler Error** | Byte stream class does not extend `Reader`. |
| `new BufferedReader(new FileInputStream(file))` | **Compiler Error** | `BufferedReader` requires a `Reader`, not an `InputStream`. |
| `new BufferedReader(new InputStreamReader(new FileInputStream(file)))` | **Compiles/valid** | `InputStreamReader` bridges bytes to characters. |
| `new InputStreamReader(in, StandardCharsets.UTF_8)` | **Valid** | Decodes bytes as UTF-8 characters. |
| `new PrintStream(out)` with `out` an `OutputStream` | **Valid** | `PrintStream` wraps an output byte stream. |
| `PrintWriter.println("x")` without catch/throws | **Compiles** | Print methods do not declare checked `IOException`. |
| `BufferedReader.readLine()` without catch/throws | **Compiler Error** | `readLine()` declares checked `IOException`. |
| `new FileInputStream("missing.txt")` | **Runtime Exception** | Checked `FileNotFoundException` (subclass of `IOException`). |
| `new FileReader("missing.txt")` | **Runtime Exception** | Checked `FileNotFoundException`. |
| `Files.newInputStream(missingPath)` | **Runtime Exception** | Checked `NoSuchFileException`/`IOException`. |
| `new FileOutputStream("out.txt")` on nonexistent file | **Valid** | Creates/truncates file; parent directory must exist. |
| `new FileOutputStream(existing, true)` | **Valid** | Appends rather than truncating. |
| `new FileOutputStream(existing, false)` | **Valid** | Truncates existing file (default behavior). |
| `PrintWriter.printf("%d", "not-a-number")` | **Runtime Exception** | Unchecked `IllegalFormatConversionException` (`IllegalFormatException`). |
| `PrintWriter.printf("%d", 42)` | **Valid output:** `42` | Format specifier matches argument. |
| `System.out.println("x")` after `System.out.close()` | **No exception; no output**, `checkError()` becomes `true` | `PrintStream` suppresses I/O errors and records trouble. |
| `new BufferedWriter(new FileWriter(path))` without closing/flushing | **Data may be lost/still buffered** | Must flush/close to guarantee output. |
| `try-with-resources` with `BufferedReader` | **Valid; auto-closes** | Resources close in reverse order, even on exception. |
| Reading `readAllBytes()` on empty stream | **Valid output:** `byte[0]` | Zero bytes until EOF. |
| `read()` return value cast directly to `byte` compared with `-1` | **Logic bug** | Casting `-1` to byte yields `-1` but other values become signed; compare `int` result with `-1` before cast. |
| `InputStream.read(byte[])` returning fewer bytes than array length | **Valid** | Single read is not guaranteed to fill the array; loop or use `readAllBytes`/`readNBytes`. |
| `PrintWriter` constructor with nonexistent parent directory | **Runtime Exception** | Checked `FileNotFoundException` (wrapped in print stream creation). |

---

## 2. Code Snippets & Edge-Case Examples

### A. Byte Streams with `ByteArrayInputStream` and `ByteArrayOutputStream`
```java
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

public class ByteStreamDemo {
    public static void main(String[] args) throws IOException {
        byte[] data = "hello".getBytes(StandardCharsets.UTF_8);

        try (ByteArrayInputStream in = new ByteArrayInputStream(data);
             ByteArrayOutputStream out = new ByteArrayOutputStream()) {

            int b;
            while ((b = in.read()) != -1) {
                out.write(b); // low 8 bits
            }

            System.out.println(out.size()); // 5
            System.out.println(out.toString(StandardCharsets.UTF_8)); // hello
        }

        try (ByteArrayInputStream in = new ByteArrayInputStream(data)) {
            byte[] all = in.readAllBytes();
            System.out.println(new String(all, StandardCharsets.UTF_8)); // hello
        }
    }
}
// Output:
// 5
// hello
// hello
```

### B. Character Streams with `StringReader` and `StringWriter`
```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.StringReader;
import java.io.StringWriter;

public class CharacterStreamDemo {
    public static void main(String[] args) throws IOException {
        StringWriter sw = new StringWriter();
        try (BufferedWriter writer = new BufferedWriter(sw)) {
            writer.write("first");
            writer.newLine();
            writer.write("second");
            writer.flush();
        }

        System.out.println(sw.toString().replace(System.lineSeparator(), "|")); // first|second

        try (BufferedReader reader = new BufferedReader(new StringReader("alpha\nbeta"))) {
            System.out.println(reader.readLine()); // alpha
            System.out.println(reader.readLine()); // beta
            System.out.println(reader.readLine()); // null
        }
    }
}
// Output:
// first|second
// alpha
// beta
// null
```

### C. Byte-to-Character Bridge and `PrintWriter`
```java
import java.io.BufferedReader;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.io.PrintWriter;
import java.nio.charset.StandardCharsets;

public class BridgeDemo {
    public static void main(String[] args) throws IOException {
        byte[] utf8 = "café".getBytes(StandardCharsets.UTF_8);

        try (InputStreamReader reader =
                 new InputStreamReader(new ByteArrayInputStream(utf8), StandardCharsets.UTF_8);
             BufferedReader buffered = new BufferedReader(reader)) {
            System.out.println(buffered.readLine()); // café
        }

        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        try (OutputStreamWriter writer =
                 new OutputStreamWriter(bytes, StandardCharsets.UTF_8);
             PrintWriter pw = new PrintWriter(writer, true)) {
            pw.println("first");
            pw.printf("value=%d%n", 42);
        }

        System.out.print(bytes.toString(StandardCharsets.UTF_8)); // first\nvalue=42\n
        showMissing("missing.txt");
    }

    static void showMissing(String path) {
        try {
            new java.io.FileInputStream(path);
        } catch (FileNotFoundException e) {
            System.out.println("missing file"); // missing file
        }
    }
}
// Output:
// café
// first
// value=42
// missing file
```

### D. `read()` Returns `int`, Not `byte`
```java
import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;

public class ReadReturnDemo {
    public static void main(String[] args) throws IOException {
        byte[] data = { (byte) 0xFF, 'A' };
        try (ByteArrayInputStream in = new ByteArrayInputStream(data)) {
            int first = in.read();
            System.out.println(first); // 255 (unsigned 0..255)
            System.out.println((byte) first); // -1
            System.out.println(in.read()); // 65
            System.out.println(in.read()); // -1 (EOF)
        }

        // Compare the int result with -1 before casting.
        try (ByteArrayInputStream in =
                 new ByteArrayInputStream("ok".getBytes(StandardCharsets.UTF_8))) {
            while (in.read() != -1) {
                // consume stream
            }
            System.out.println("done"); // done
        }
    }
}
// Output:
// 255
// -1
// 65
// -1
// done
```

### E. File Stream Creation and Checked Exception
```java
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class FileStreamDemo {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("file-stream-demo", ".bin");
        try {
            Files.writeString(file, "abc");

            try (FileInputStream in = new FileInputStream(file.toFile())) {
                System.out.println(in.read()); // 97
                System.out.println(in.read()); // 98
                System.out.println(in.read()); // 99
                System.out.println(in.read()); // -1
            }

            Path missing = file.resolveSibling("definitely-missing.bin");
            try {
                new FileInputStream(missing.toFile());
            } catch (FileNotFoundException e) {
                System.out.println("FileNotFoundException"); // FileNotFoundException
            }
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// 97
// 98
// 99
// -1
// FileNotFoundException
```

### F. Stream Wrapping Compile Trap
```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;

public class WrappingDemo {
    public static void main(String[] args) throws IOException {
        Path file = Files.createTempFile("wrapping-demo", ".txt");
        try {
            // DOES NOT COMPILE: BufferedReader needs a Reader, not an InputStream
            // BufferedReader wrong = new BufferedReader(new FileInputStream(file.toFile()));

            // Correct: bridge the byte stream to a character stream.
            try (BufferedReader reader = new BufferedReader(
                     new InputStreamReader(new FileInputStream(file.toFile()),
                                           StandardCharsets.UTF_8));
                 BufferedWriter writer = new BufferedWriter(
                     new OutputStreamWriter(new FileOutputStream(file.toFile()),
                                            StandardCharsets.UTF_8))) {
                writer.write("line\n");
                writer.flush();
                System.out.println(reader.readLine()); // line
            }
        } finally {
            Files.deleteIfExists(file);
        }
    }
}
// Output:
// line
```
