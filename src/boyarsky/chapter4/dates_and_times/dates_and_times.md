# Working with Dates and Times (OCP Java SE 21 | 1Z0-830)

**Chapter 4: Core APIs** | Scope: `java.time` types, creation and immutability, arithmetic, parsing/formatting, time zones, and duration/period traps.

---

## 1. Core Concepts & Exam Rules

### A. Core `java.time` Types
| Type | Represents | Example Creation |
| :--- | :--- | :--- |
| `LocalDate` | Date without time or zone | `LocalDate.of(2026, 12, 31)` |
| `LocalTime` | Time without date or zone | `LocalTime.of(14, 30)` |
| `LocalDateTime` | Date and time without zone | `LocalDateTime.of(2026, 12, 31, 14, 30)` |
| `ZonedDateTime` | Date/time with time zone | `ZonedDateTime.now()` / `atZone(zone)` |
| `Instant` | Point on timeline in UTC | `Instant.now()` |
| `Period` | Date-based amount (years/months/days) | `Period.of(1, 2, 3)` |
| `Duration` | Time-based amount (days/hours/min/sec/nanos) | `Duration.ofHours(2)` |
| `ZoneId` / `ZoneOffset` | Time-zone identifier/offset | `ZoneId.of("America/New_York")` |

* **Immutability:** All `java.time` objects are immutable; arithmetic methods return **new** objects and never modify the original.
* **No public constructors:** Use static factories such as `of`, `now`, `parse`, `ofEpochSecond`.
* **Months:** Values are `1`–`12` (calendar-friendly), unlike old `Calendar`/`Date` zero-based months.
* **`LocalDateTime` vs. `ZonedDateTime`:** `LocalDateTime` has no zone and cannot represent a global instant unambiguously; `Instant` is always UTC.

### B. Manipulation and Conversion
* **Period** works with dates (`LocalDate.plus(period)`), not times (`LocalTime.plus(period)` throws `UnsupportedTemporalTypeException`).
* **Duration** works with times/instants; `Duration.between(LocalTime, LocalTime)` works.
* **`plus`/`minus` methods:** Return new instances; chain calls rather than ignoring return values.
* **ChronoUnit:** `date.plus(3, ChronoUnit.DAYS)` alternative to `plusDays(3)`.
* **`with` methods:** Replace a field, e.g., `date.withYear(2027)`; invalid values throw `DateTimeException`.
* **`atStartOfDay()` / `atTime()`:** Combine date/time; `toLocalDate()`, `toLocalTime()`, `toInstant()` conversions.

### C. Parsing and Formatting
* **`parse(CharSequence)`** uses ISO format by default; invalid text throws `DateTimeParseException`.
* **`DateTimeFormatter`:** Immutable thread-safe formatter; create with `ofPattern(...)` or predefined constants (`ISO_LOCAL_DATE`, etc.).
  * `ofPattern` with invalid pattern throws `IllegalArgumentException`.
  * Formatting with mismatched type may throw `UnsupportedTemporalTypeException`.
* **`DateTimeFormatter.ofLocalizedDate(FormatStyle)`** uses locale-sensitive formats.

### D. Common Traps
* **Ignoring immutable return value:** `date.plusDays(1);` compiles but does not change `date`.
* **Invalid date/time:** `LocalDate.of(2026, 2, 29)` throws `DateTimeException` (2026 is not a leap year).
* **`LocalTime` max boundaries:** `LocalTime.of(23, 59, 59, 999_999_999)` valid; hour 24 or minute 60 throws.
* **Null values:** Most methods reject `null` with `NullPointerException`.
* **`Duration.toDays()` truncates** toward zero; use `toHours()`/`toMinutes()` carefully for large durations.

---

### E. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `LocalDate.of(2026, 12, 31)` | **Valid** | Valid date. |
| `LocalDate.of(2026, 2, 29)` | **Runtime Exception** | `DateTimeException` (invalid date). |
| `LocalTime.of(24, 0)` | **Runtime Exception** | `DateTimeException` (hour must be 0–23). |
| `date.plusDays(1);` without assignment | **Compiles; date unchanged** | `LocalDate` is immutable; return value discarded. |
| `LocalDate d = LocalDate.now().plusDays(1);` | **Valid** | New instance assigned. |
| `LocalDate.parse("2026-13-01")` | **Runtime Exception** | `DateTimeParseException` |
| `LocalDate.parse("12/31/2026")` | **Runtime Exception** | ISO format expected without formatter. |
| `LocalDate.parse("12/31/2026", DateTimeFormatter.ofPattern("MM/dd/yyyy"))` | **Valid** | Custom formatter matches. |
| `DateTimeFormatter.ofPattern("MMM dd, yyyy").format(LocalDate.now())` | **Valid** | Locale affects month text. |
| `LocalTime.now().plus(Period.ofDays(1))` | **Runtime Exception** | `Period` is date-based; `UnsupportedTemporalTypeException`. |
| `Duration.between(t1, t2)` | **Valid** | Can be negative if `t2` is before `t1`. |
| `Duration.ofHours(25).toDays()` | **Valid output:** `1` | Truncates partial day. |
| `ZoneId.of("Not/AZone")` | **Runtime Exception** | `ZoneRulesException` (subclass of `DateTimeException`). |
| `LocalDateTime.now().toInstant()` | **Compiler Error** | `LocalDateTime` has no zone; `toInstant(ZoneOffset)` requires offset. |
| `new LocalDate(2026, 1, 1)` | **Compiler Error** | No public constructor; use static factory. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Core Working Syntax: Creation, Immutability, and Arithmetic
```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Period;

public class DateTimeBasics {
    public static void main(String[] args) {
        LocalDate date = LocalDate.of(2026, 12, 31);
        LocalDate nextYear = date.plusYears(1);
        System.out.println(date);      // 2026-12-31
        System.out.println(nextYear);  // 2027-12-31

        LocalTime time = LocalTime.of(14, 30);
        System.out.println(time.plusHours(2)); // 16:30

        LocalDateTime dt = LocalDateTime.of(date, time);
        System.out.println(dt); // 2026-12-31T14:30

        Period period = Period.of(1, 2, 3);
        System.out.println(date.plus(period)); // 2028-03-03
    }
}
```

### B. Parsing and Formatting
```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

public class DateTimeFormatting {
    public static void main(String[] args) {
        LocalDate date = LocalDate.parse("2026-12-31");
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("MM/dd/yyyy");

        String formatted = date.format(formatter);
        System.out.println(formatted); // 12/31/2026

        LocalDate parsed = LocalDate.parse("12/31/2026", formatter);
        System.out.println(parsed); // 2026-12-31

        DateTimeFormatter localized = DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.US);
        System.out.println(date.format(localized)); // December 31, 2026
    }
}
```

### C. Duration, Period, and Instant
```java
import java.time.Duration;
import java.time.Instant;
import java.time.LocalTime;
import java.time.Period;

public class DurationPeriodDemo {
    public static void main(String[] args) {
        LocalTime start = LocalTime.of(9, 0);
        LocalTime end = LocalTime.of(11, 30);
        Duration d = Duration.between(start, end);
        System.out.println(d);          // PT2H30M
        System.out.println(d.toMinutes()); // 150

        Period p = Period.between(java.time.LocalDate.of(2020, 1, 1),
                                   java.time.LocalDate.of(2023, 3, 15));
        System.out.println(p); // P3Y2M14D

        Instant now = Instant.now();
        System.out.println(now.plusSeconds(60)); // 60 seconds later
    }
}
```

### D. Edge Cases & Runtime Traps
```java
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.Period;
import java.time.format.DateTimeParseException;

public class DateTimeTraps {
    public static void main(String[] args) {
        // LocalDate.of(2026, 2, 29);              // DateTimeException
        // LocalTime.of(24, 0);                    // DateTimeException
        // LocalDate.parse("12/31/2026");          // DateTimeParseException
        // LocalTime.now().plus(Period.ofDays(1)); // UnsupportedTemporalTypeException
        // ZoneId.of("Not/AZone");                 // ZoneRulesException

        LocalDate date = LocalDate.of(2026, 1, 1);
        date.plusDays(10); // return value ignored; date remains 2026-01-01
        System.out.println(date); // 2026-01-01
    }
}
```
