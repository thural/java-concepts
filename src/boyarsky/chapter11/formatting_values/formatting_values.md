# Formatting Values (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: `String.format`, `printf`, `Formatter`, format specifiers/flags/precision, temporal formatting, `DecimalFormat` patterns, and format exceptions.

---

## 1. Core Concepts & Exam Rules

### A. Formatting APIs
* `String.format(String format, Object... args)` returns formatted text using the default locale.
* `String.format(Locale locale, String format, Object... args)` uses an explicit locale for locale-sensitive output.
* `System.out.printf(format, args)` (and other `PrintStream` instances) prints formatted text; `printf` returns the `PrintStream`.
* `Formatter` is the underlying class: `new Formatter().format(fmt, args).toString()` builds a string; `new Formatter(Locale)` or `format(Locale, ...)` supports locale-specific formatting. `Formatter` also implements `Closeable`.
* `String.formatted(Object... args)` is an instance method (Java 15+) equivalent to `String.format(this, args)` using the default locale.
* Format specifier syntax:
  ```text
  %[argument_index$][flags][width][.precision]conversion
  ```
  Only `%` and the conversion character are required for a basic specifier (for example, `%s`, `%d`, `%f`).
* Format strings may contain ordinary literal text mixed with specifiers; `%%` emits a percent sign and `%n` emits the platform line separator (neither consumes an argument).

### B. Common Conversions
| Conversion | Argument type / behavior | Example result |
| :--- | :--- | :--- |
| `%s` / `%S` | General string; `null` prints `"null"`; `%S` uppercases | `String.format("%s", "hi")` -> `hi`; `%S` -> `HI` |
| `%b` / `%B` | Boolean: `null` -> `false`; `Boolean` value used; any other non-null -> `true`; `%B` uppercases | `%b` with `null` -> `false`; with `"x"` -> `true` |
| `%h` / `%H` | Hexadecimal hash code; `null` -> `"null"` | `%h` of `"hi"` -> `d01` |
| `%c` / `%C` | Character (or integer code point converted to char) | `%c` with `65` -> `A` |
| `%d` | Decimal integer (integral types, `BigInteger`); not floating point | `%d` with `42` -> `42` |
| `%o` | Octal integer | `%o` with `8` -> `10` |
| `%x` / `%X` | Hexadecimal integer; `%X` uppercase | `%x` with `255` -> `ff`; `%X` -> `FF` |
| `%e` / `%E` | Scientific notation for floating point | `%e` with `12345.678` -> `1.234568e+04` |
| `%f` | Decimal floating point; default six digits after decimal | `%f` with `3.14` -> `3.140000` |
| `%g` / `%G` | General floating-point format (compact choice of fixed/scientific) | `%g` with `12345.678` -> `12345.7` |
| `%a` / `%A` | Hexadecimal floating-point notation | `%a` with `1.0` -> `0x1.0p0` |
| `%t` / `%T` | Date/time prefix followed by a conversion suffix (e.g. `%tY`, `%tF`) | See temporal table below |
| `%%` | Literal `%`; consumes no argument | `%%` -> `%` |
| `%n` | Platform line separator; consumes no argument | `\n` on Unix, `\r\n` on Windows |

* `%s` calls `toString()` on non-null objects.
* `%d`, `%o`, and `%x` accept integral types; passing a floating-point value (`double`/`Float`) or incompatible reference type throws `IllegalFormatConversionException` at runtime.
* `%f`, `%e`, and `%g` require floating-point/`BigDecimal`-compatible values; passing an `int` to `%f` throws `IllegalFormatConversionException`.
* Conversion letter case generally changes output case: `%s` vs `%S`, `%b` vs `%B`, `%x` vs `%X`, `%e` vs `%E`, `%t` vs `%T`.
* `%t` is always followed by a suffix character; a bare `%t` is not a complete specifier.

### C. Flags, Width, and Precision
| Flag | Effect |
| :--- | :--- |
| `-` | Left-justify within the width (default is right-justified) |
| `+` | Include a sign for positive numeric values |
| space | Leading space for non-negative values (instead of `+`) |
| `0` | Zero-pad numeric output to the width |
| `,` | Locale-specific grouping separator for numbers |
| `(` | Enclose negative numbers in parentheses |
| `#` | Alternate form (for example `0x` for hex, leading `0` for octal) |
| `<` | Reuse the previously formatted argument |

* **Width** is the minimum number of characters; output wider than the width is not truncated.
* **Precision** for floating-point conversions is the number of digits after the decimal point (rounded); for `%s` it is the maximum number of characters (truncates).
* Precision is not permitted on integral conversions such as `%d`; using `%.2d` throws `IllegalFormatPrecisionException`.
* **Argument indexing:** `%2$s` selects the second argument (1-based); `%1$s` selects the first; `%<s` reuses the previous argument.
* Extra arguments beyond those referenced are ignored.
* Missing arguments referenced by the format string throw `MissingFormatArgumentException` at runtime.
* Invalid conversion characters throw `UnknownFormatConversionException`; incompatible argument types throw `IllegalFormatConversionException`. These are unchecked subclasses of `IllegalFormatException` (which extends `IllegalArgumentException`).
* `String.format` and `Formatter` do not declare checked exceptions; format errors are runtime exceptions.

### D. Formatting Dates and Times with `%t`
`%t` consumes one date/time argument for each specifier; each specifier needs its own argument unless you reuse an argument index or `%<`.

| Specifier | Meaning | Example for 2025-03-07 (Friday) |
| :--- | :--- | :--- |
| `%tY` | Four-digit year | `2025` |
| `%ty` | Two-digit year | `25` |
| `%tm` | Two-digit month (01-12) | `03` |
| `%td` | Two-digit day of month (01-31) | `07` |
| `%tB` | Full month name (locale-sensitive) | `March`; German locale: `März` |
| `%tb` | Abbreviated month name | `Mar` |
| `%tA` | Full weekday name | `Friday` |
| `%ta` | Abbreviated weekday name | `Fri` |
| `%tH` | Hour, 24-hour clock (00-23) | `14` |
| `%tI` | Hour, 12-hour clock (01-12) | `02` |
| `%tM` | Minute (00-59) | `05` |
| `%tS` | Second (00-59) | `09` |
| `%tL` | Millisecond (000-999) | `000` |
| `%tF` | ISO date `yyyy-mm-dd` | `2025-03-07` |
| `%tD` | US-style date `mm/dd/yy` | `03/07/25` |
| `%tT` | Time `HH:MM:SS` | `14:05:09` |
| `%tZ` | Time-zone name | `UTC` (with `ZonedDateTime`) |
| `%tz` | Time-zone offset | `+0000` (with `ZonedDateTime`) |
| `%tQ` | Milliseconds since epoch | Works for `Date`, `Calendar`, `Instant`; **not** `LocalDateTime`/`LocalDate` |

* `String.format` supports temporal objects such as `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `Instant` (where suffix applies), `Date`, and `Calendar`.
* Unsupported temporal type/suffix combinations throw `IllegalFormatConversionException` at runtime (for example, `%tQ` with `LocalDateTime`).
* Month/day names and numeric locale conventions are affected by the provided `Locale`; for explicit deterministic output, pass `Locale.US` or another chosen locale.
* Uppercase `%T` produces uppercase variants of the corresponding temporal conversion.

### E. Number Formatting with `DecimalFormat`
* `DecimalFormat` is a concrete `NumberFormat` subclass configured with a pattern and optional `DecimalFormatSymbols`.
* Pattern characters:
  * `0` — required digit (zero if absent)
  * `#` — optional digit (absent if zero)
  * `.` — decimal separator
  * `,` — grouping separator
  * `;` — separates positive and negative subpatterns
  * `%` — multiplies by 100 and inserts percent sign
  * `¤` (`\u00A4`) — currency sign
  * `'` — quotes a literal in a pattern
  * `E` — scientific notation exponent
* Example patterns:
  * `"0.00"` -> always two decimal places (`12.3` -> `12.30`)
  * `"#.##"` -> up to two optional decimals (`12.3` -> `12.3`; `12.0` -> `12`)
  * `"00000"` -> zero-pads to five digits (`42` -> `00042`)
  * `"0.00%"` -> percent with two decimals (`0.1234` -> `12.34%`)
  * `"\u00A4#,##0.00"` -> currency symbol, grouping, two decimals
  * `"#,##0.00;(#,##0.00)"` -> negative values in parentheses (`-1234.5` -> `(1,234.50)`)
* Locale symbols can be supplied explicitly:
  ```java
  DecimalFormat df = new DecimalFormat(
      "\u00A4#,##0.00",
      DecimalFormatSymbols.getInstance(Locale.US)
  );
  ```
* `DecimalFormat.parse(String)` returns a `Number` and declares checked `ParseException`. It parses a prefix and can stop before trailing characters (`"12.3xyz"` -> `12.3`); if no valid prefix exists, `ParseException` is thrown.
* `NumberFormat` factory methods (general, currency, percent, integer) are covered in the localization notes; they use the same underlying formatting/parsing machinery.
* `String.format("%.2f", value)` and `DecimalFormat` both round to the requested number of digits, but only `DecimalFormat` uses custom pattern symbols/subpatterns; `String.format` supports flags and width inline.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

*`DecimalFormat` rows below assume US locale symbols (`DecimalFormatSymbols.getInstance(Locale.US)`); `%t` rows assume the stated locale or default English month names for clarity.*

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `String.format("[%5d]", 42)` | **Valid output:** `[   42]` | Right-justified in width 5. |
| `String.format("[%-5d]", 42)` | **Valid output:** `[42   ]` | Left-justified in width 5. |
| `String.format("[%05d]", 42)` | **Valid output:** `[00042]` | Zero-padded to width 5. |
| `String.format("[%+d] [% d]", 5, 5)` | **Valid output:** `[+5] [ 5]` | Sign and space flags. |
| `String.format("%,d", 1234567)` | **Valid output:** `1,234,567` | Grouping separator. |
| `String.format("%.2f", 3.14159)` | **Valid output:** `3.14` | Two digits after decimal, rounded. |
| `String.format("[%05.2f]", 3.14159)` | **Valid output:** `[03.14]` | Width 5, two decimal places, zero-padded. |
| `String.format("%(,.2f", -1234.5)` | **Valid output:** `(1,234.50)` | Negative parentheses + grouping + precision. |
| `String.format("%.3s", "abcdef")` | **Valid output:** `abc` | String precision truncates to 3 characters. |
| `String.format("%S", "hi")` | **Valid output:** `HI` | Uppercase conversion. |
| `String.format("[%b] [%b] [%b]", null, Boolean.FALSE, "x")` | **Valid output:** `[false] [false] [true]` | `%b` null/Boolean/non-Boolean rules. |
| `String.format("%c", 65)` | **Valid output:** `A` | Integer code converted to character. |
| `String.format("[%o %x %X]", 8, 255, 255)` | **Valid output:** `[10 ff FF]` | Octal/hex conversions. |
| `String.format("[%#x %#o]", 255, 8)` | **Valid output:** `[0xff 010]` | Alternate form prefixes. |
| `String.format("%e", 12345.678)` | **Valid output:** `1.234568e+04` | Scientific notation. |
| `String.format("%g", 12345.678)` | **Valid output:** `12345.7` | General floating-point format. |
| `String.format("%2$s %1$s", "a", "b")` | **Valid output:** `b a` | Explicit 1-based argument indexes. |
| `String.format("%s %<s", "a")` | **Valid output:** `a a` | `<` reuses previous argument. |
| `String.format("%s %s", "a", "b", "c")` | **Valid output:** `a b` | Extra arguments are ignored. |
| `String.format("%2$s", "only")` | **Runtime Exception** | `MissingFormatArgumentException`. |
| `String.format("%q", "a")` | **Runtime Exception** | `UnknownFormatConversionException`. |
| `String.format("%d", "hi")` | **Runtime Exception** | `IllegalFormatConversionException`. |
| `String.format("%f", 1)` | **Runtime Exception** | `IllegalFormatConversionException` (Integer to float conversion). |
| `String.format("%.2d", 5)` | **Runtime Exception** | `IllegalFormatPrecisionException`. |
| `String.format(Locale.GERMANY, "%,.2f", 1234.5)` | **Valid output:** `1.234,50` | Locale-specific decimal and grouping separators. |
| `String.format("%tY-%tm-%td", date, date, date)` | **Valid output:** `2025-03-07` | Three `%t` specifiers each need argument. |
| `String.format("%tQ", LocalDateTime.of(2025, 3, 7, 14, 5))` | **Runtime Exception** | `IllegalFormatConversionException` for unsupported `Q` on `LocalDateTime`. |
| `String.format("%tQ", new Date(0L))` | **Valid output:** `0` | Epoch milliseconds for `Date`. |
| `String.format(Locale.GERMANY, "%tB", LocalDate.of(2025, 3, 7))` | **Valid output:** `März` | Locale-sensitive month name. |
| `new DecimalFormat("0.00").format(12.3)` | **Valid output:** `12.30` | Required decimal digits. |
| `new DecimalFormat("#.##").format(12.0)` | **Valid output:** `12` | Optional decimal digits omitted. |
| `new DecimalFormat("00000").format(42)` | **Valid output:** `00042` | Required leading zeros. |
| `new DecimalFormat("0.00%").format(0.1234)` | **Valid output:** `12.34%` | Percent scales by 100. |
| `new DecimalFormat("\u00A4#,##0.00", DecimalFormatSymbols.getInstance(Locale.US)).format(1234.5)` | **Valid output:** `$1,234.50` | Currency pattern with US symbols. |
| `new DecimalFormat("#,##0.00;(#,##0.00)").format(-1234.5)` | **Valid output:** `(1,234.50)` | Negative subpattern. |
| `new DecimalFormat("0.00").parse("12.3xyz")` | **Valid output:** `12.3` | Parses prefix; trailing text ignored. |
| `new DecimalFormat("0.00").parse("abc")` | **Checked Exception** | `ParseException` is thrown at runtime when invoked; must handle/declare. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Flags, Width, and Precision
```java
import java.util.Locale;

public class FormatFlagsDemo {
    public static void main(String[] args) {
        System.out.println(String.format("[%5d]", 42));          // [   42]
        System.out.println(String.format("[%-5d]", 42));         // [42   ]
        System.out.println(String.format("[%05d]", 42));         // [00042]
        System.out.println(String.format("[%+d] [% d]", 5, 5));  // [+5] [ 5]
        System.out.println(String.format("%,d", 1234567));       // 1,234,567
        System.out.println(String.format("%.2f", 3.14159));      // 3.14
        System.out.println(String.format("[%05.2f]", 3.14159));  // [03.14]
        System.out.println(String.format("%(,.2f", -1234.5));    // (1,234.50)
        System.out.println(String.format("%.3s", "abcdef"));     // abc
        System.out.println(String.format(Locale.GERMANY, "%,.2f", 1234.5)); // 1.234,50
    }
}
```

### B. Conversions, Indexing, and Literal Escapes
```java
public class FormatConversionsDemo {
    public static void main(String[] args) {
        System.out.println(String.format("%S", "hi")); // HI
        System.out.println(String.format("[%b] [%b] [%b]",
            null, Boolean.FALSE, "anything")); // [false] [false] [true]
        System.out.println(String.format("%c", 65)); // A
        System.out.println(String.format("[%o %x %X]", 8, 255, 255)); // [10 ff FF]
        System.out.println(String.format("[%#x %#o]", 255, 8)); // [0xff 010]
        System.out.println(String.format("%e", 12345.678)); // 1.234568e+04
        System.out.println(String.format("%g", 12345.678)); // 12345.7

        System.out.println(String.format("%2$s %1$s", "a", "b")); // b a
        System.out.println(String.format("%s %<s", "a")); // a a
        System.out.println(String.format("100%% complete%nnext line"));
        // Output:
        // 100% complete
        // next line
    }
}
```

### C. Formatting Dates and Times
```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.util.Date;
import java.util.Locale;

public class TemporalFormattingDemo {
    public static void main(String[] args) {
        LocalDate date = LocalDate.of(2025, 3, 7);
        LocalDateTime dateTime = LocalDateTime.of(2025, 3, 7, 14, 5, 9);
        ZonedDateTime zoned = ZonedDateTime.of(dateTime, ZoneId.of("UTC"));

        System.out.println(String.format("%tY-%tm-%td", date, date, date)); // 2025-03-07
        System.out.println(String.format("%tF", date)); // 2025-03-07
        System.out.println(String.format("%tB %tb", date, date)); // March Mar
        System.out.println(String.format("%tA %ta", date, date)); // Friday Fri
        System.out.println(String.format("%tT", dateTime)); // 14:05:09
        System.out.println(String.format("%tH:%tM:%tS", dateTime, dateTime, dateTime)); // 14:05:09
        System.out.println(String.format(Locale.GERMANY, "%tB", date)); // März
        System.out.println(String.format(Locale.US, "%tZ %tz", zoned, zoned)); // UTC +0000
        System.out.println(String.format("%tQ", new Date(0L))); // 0

        // Compiles, but throws IllegalFormatConversionException at runtime:
        // String.format("%tQ", dateTime);
    }
}
```

### D. `DecimalFormat` Patterns
```java
import java.text.DecimalFormat;
import java.text.DecimalFormatSymbols;
import java.util.Locale;

public class DecimalFormatDemo {
    static DecimalFormat us(String pattern) {
        return new DecimalFormat(pattern, DecimalFormatSymbols.getInstance(Locale.US));
    }

    public static void main(String[] args) {
        System.out.println(us("0.00").format(12.3)); // 12.30
        System.out.println(us("#.##").format(12.3)); // 12.3
        System.out.println(us("#.##").format(12.0)); // 12
        System.out.println(us("00000").format(42)); // 00042
        System.out.println(us("0.00%").format(0.1234)); // 12.34%

        DecimalFormat currency = us("\u00A4#,##0.00");
        System.out.println(currency.format(1234.5)); // $1,234.50

        DecimalFormat accounting = us("#,##0.00;(#,##0.00)");
        System.out.println(accounting.format(-1234.5)); // (1,234.50)
    }
}
```

### E. Format Exceptions and Parsing
```java
import java.text.DecimalFormat;
import java.text.ParseException;
import java.util.IllegalFormatException;

public class FormatExceptionsDemo {
    public static void main(String[] args) {
        try {
            System.out.println(String.format("%d", "hi"));
        } catch (IllegalFormatException e) {
            System.out.println(e.getClass().getSimpleName());
            // IllegalFormatConversionException
        }

        try {
            System.out.println(String.format("%2$s", "only"));
        } catch (IllegalFormatException e) {
            System.out.println(e.getClass().getSimpleName());
            // MissingFormatArgumentException
        }

        try {
            System.out.println(String.format("%q", "a"));
        } catch (IllegalFormatException e) {
            System.out.println(e.getClass().getSimpleName());
            // UnknownFormatConversionException
        }

        try {
            System.out.println(String.format("%.2d", 5));
        } catch (IllegalFormatException e) {
            System.out.println(e.getClass().getSimpleName());
            // IllegalFormatPrecisionException
        }

        DecimalFormat us = new DecimalFormat(
            "0.00",
            java.text.DecimalFormatSymbols.getInstance(java.util.Locale.US)
        );

        try {
            Number parsed = us.parse("12.3xyz");
            System.out.println(parsed); // 12.3
        } catch (ParseException e) {
            System.out.println("parse failed");
        }

        try {
            us.parse("abc");
        } catch (ParseException e) {
            System.out.println("unparseable"); // unparseable
        }
    }
}
```
