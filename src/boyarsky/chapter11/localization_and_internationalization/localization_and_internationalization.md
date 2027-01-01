# Localization and Internationalization (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: `Locale` creation and accessors, default locale categories, locale-sensitive number and date/time formatting/parsing, and localization traps.

---

## 1. Core Concepts & Exam Rules

### A. `Locale` Fundamentals
* A `Locale` represents a language, country/region, optional script, and/or variant. It is **not** a time zone, currency, or file-encoding object; formatting APIs use the locale to choose language and regional conventions.
* **Common constants:** `Locale.US`, `Locale.UK`, `Locale.CANADA`, `Locale.CANADA_FRENCH`, `Locale.FRANCE`, `Locale.GERMANY`, `Locale.JAPAN`, `Locale.CHINA`, `Locale.ENGLISH`, `Locale.ROOT`.
* **Creation options:**
  * Constants or `Locale.forLanguageTag("fr-CA")` (BCP 47 language tag).
  * `new Locale.Builder().setLanguage("en").setRegion("US").build()` — modern builder API. `build()` is required to produce the `Locale`.
  * `new Locale("en", "US")` — legacy constructors are deprecated in modern Java but still compile (with a deprecation warning).
* `Locale.Builder.setLanguage`/`setRegion` validate syntax; invalid input such as `setLanguage("en_US")` throws unchecked `IllformedLocaleException`.
* **Accessors:**
  * `getLanguage()` — lower-case language code (for example `en`).
  * `getCountry()` — upper-case country/region code (for example `US`); empty if none.
  * `getVariant()` — variant string (often empty).
  * `toString()` — underscore form such as `en_US`; `Locale.ROOT.toString()` is the empty string.
  * `toLanguageTag()` — BCP 47 form such as `en-US`; `Locale.ROOT.toLanguageTag()` is `und`.
  * `getDisplayLanguage()`/`getDisplayCountry()` — human-readable names; overloads accept a display `Locale`.
* Two locales are equal when their language, country, variant, script, and extensions match. `Locale.US.equals(Locale.forLanguageTag("en-US"))` is `true`.
* `Locale.getAvailableLocales()`, `Locale.getISOCountries()`, and `Locale.getISOLanguages()` expose supported values; they do not list all language/country combinations.

### B. Default Locale and Categories
* `Locale.getDefault()` returns the JVM default locale; `Locale.setDefault(Locale)` changes it globally for the process.
* Java 7+ supports two categories in `Locale.Category`:
  * `Locale.Category.FORMAT` — locale used for formatting numbers, dates, etc.
  * `Locale.Category.DISPLAY` — locale used for UI/display text.
* `Locale.getDefault(Locale.Category)` returns the category’s locale; `Locale.setDefault(Locale.Category, Locale)` changes only that category.
* `Locale.setDefault(Locale)` sets the global default and both categories. A subsequent category-specific `setDefault` changes only that category, leaving the global default and other category unchanged.
* Formatting and parsing methods without an explicit `Locale` parameter generally use the default formatting locale; passing an explicit `Locale` overrides the default.
* Tests often run under an environment-dependent default locale; examples/tests requiring stable output should pass an explicit locale or restore the default after changing it.

### C. Locale-Sensitive Numbers (`NumberFormat`)
* `java.text.NumberFormat` is an abstract class; obtain instances through factory methods:
  * `getInstance()` / `getNumberInstance()` — general number formatting.
  * `getIntegerInstance()` — integer formatting (rounds fractional values).
  * `getCurrencyInstance()` — currency formatting.
  * `getPercentInstance()` — percentage formatting.
  * Each has overloads taking a `Locale`: `getNumberInstance(Locale)`, `getCurrencyInstance(Locale)`, etc.
* `format(long)` / `format(double)` / `format(Object)` return locale-specific text, including grouping and decimal separators.
* Locale examples:
  * US: `1234567.89` -> `1,234,567.89`; decimal `.`; grouping `,`.
  * Germany: `1234.56` -> `1.234,56`; decimal `,`; grouping `.`.
* **Percent formatting multiplies by 100 and adds `%`:** `NumberFormat.getPercentInstance(Locale.US).format(0.256)` -> `26%` (rounded).
* **Integer formatting rounds:** `NumberFormat.getIntegerInstance(Locale.US).format(1234.56)` -> `1,235`.
* **Currency formatting** uses the locale’s currency symbol, placement, grouping, and decimal rules; US `1234.5` -> `$1,234.50`. Do not assume the currency symbol/placement is the same in other locales.
* `NumberFormat.parse(String)` returns a `Number` (`Long`/`Double` or custom numeric subtype) and declares checked `ParseException`.
  * Parsing uses the formatter’s locale symbols. US `"1,234.56"` -> `1234.56`; Germany `"1.234,56"` -> `1234.56`.
  * Parsing consumes a numeric prefix and may ignore trailing nonnumeric text: US `"123abc"` -> `123`.
  * If no valid numeric prefix exists (`"abc"`), it throws `ParseException`.
* `DecimalFormat` is the concrete `NumberFormat` subclass supporting custom patterns; see the formatting notes for pattern syntax.

### D. Locale-Sensitive Date and Time (`DateTimeFormatter`)
* `DateTimeFormatter` is immutable and thread-safe; create formatters with:
  * `DateTimeFormatter.ofPattern(String pattern, Locale locale)`
  * predefined formatters such as `DateTimeFormatter.ISO_LOCAL_DATE`
  * localized styles via `DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG).withLocale(locale)`
* Locale controls names of months/weekdays and localized patterns; the pattern itself controls field order and punctuation.
* Example with pattern `"MMMM d, yyyy"`:
  * `Locale.US`: `March 7, 2025`
  * `Locale.GERMANY`: `März 7, 2025` (month name localized; order/punctuation still from pattern)
* `LocalDate.parse(text, formatter)` parses using the formatter’s locale; `formatter.format(temporal)` produces localized text.
* `DateTimeFormatter` uses the locale attached via `ofPattern(pattern, locale)` or `withLocale(locale)`. If no locale is set, it uses the default `FORMAT` locale at formatting time.
* `String.format` temporal conversions (`%tY`, `%tB`, etc.) are another locale-sensitive formatting route; see the formatting notes.

### E. Localization Traps and Best Practices
* Do not confuse `Locale` with `ZoneId`/`TimeZone`: locale controls language/regional conventions; time zone controls clock offset/region rules.
* `Locale.setDefault` changes global state. Save `Locale.getDefault()`/category values and restore them in `finally` if a demo changes defaults.
* `Locale.forLanguageTag` and `Locale.Builder` are preferred over deprecated constructors in modern code.
* `NumberFormat` and `DateTimeFormatter` are not interchangeable with plain `String.format`: `NumberFormat` offers parsing and locale currency/percent/integer factories; `DateTimeFormatter` offers immutable pattern/localized temporal formatting.
* `NumberFormat.parse` returns `Number`, not a primitive; call `intValue()`, `doubleValue()`, etc. A `ParseException` is checked and must be handled or declared.
* `Locale` constants are reused immutable objects; `Locale` has no mutators.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `Locale.US.toString()` | **Valid output:** `en_US` | Underscore locale representation. |
| `Locale.US.getLanguage()` / `.getCountry()` | **Valid output:** `en` / `US` | Normalized language/country codes. |
| `Locale.US.toLanguageTag()` | **Valid output:** `en-US` | BCP 47 tag uses hyphen. |
| `Locale.ROOT.toString()` | **Valid output:** `""` (empty string) | Root locale has no language/country. |
| `Locale.ROOT.getLanguage()` / `.getCountry()` | **Valid output:** `""` / `""` | Empty codes for root. |
| `Locale.ROOT.toLanguageTag()` | **Valid output:** `und` | Undetermined language tag. |
| `new Locale.Builder().setLanguage("fr").setRegion("CA").build()` | **Valid output:** `fr_CA` | Builder requires `build()`. |
| `Locale.forLanguageTag("fr-CA")` | **Valid output:** `fr_CA` | BCP 47 tag parsed into locale. |
| `new Locale.Builder().setLanguage("en_US").build()` | **Runtime Exception** | `IllformedLocaleException` for invalid language syntax. |
| `Locale.forLanguageTag("xx-YY")` | **Valid locale:** `xx_YY` | Unknown codes are accepted syntactically. |
| `new Locale("en", "US")` | **Valid (deprecated; compiles with warning)** | Legacy constructor; avoid in new code. |
| `Locale.US.equals(Locale.forLanguageTag("en-US"))` | **Valid output:** `true` | Same language/country. |
| `Locale.setDefault(Locale.GERMANY); Locale.getDefault()` | **Valid output:** `de_DE` | Global default changed (environment-dependent before call). |
| `Locale.setDefault(Locale.Category.FORMAT, Locale.GERMANY)` after global `Locale.US` | **Format category:** `de_DE`; global default remains `en_US` | Category-specific setting. |
| `NumberFormat.getNumberInstance(Locale.US).format(1234567.89)` | **Valid output:** `1,234,567.89` | US grouping/decimal separators. |
| `NumberFormat.getNumberInstance(Locale.GERMANY).format(1234.56)` | **Valid output:** `1.234,56` | German separators. |
| `NumberFormat.getIntegerInstance(Locale.US).format(1234.56)` | **Valid output:** `1,235` | Integer instance rounds fractional part. |
| `NumberFormat.getPercentInstance(Locale.US).format(0.256)` | **Valid output:** `26%` | Scales by 100 and rounds. |
| `NumberFormat.getPercentInstance(Locale.US).parse("25%")` | **Valid output:** `0.25` | Percent parsing divides by 100. |
| `NumberFormat.getCurrencyInstance(Locale.US).format(1234.5)` | **Valid output:** `$1,234.50` | US currency symbol/grouping/two decimals. |
| `NumberFormat.getNumberInstance(Locale.US).parse("1,234.56")` | **Valid output:** `1234.56` (as `Double`) | Locale-specific parse; check Number type. |
| `NumberFormat.getNumberInstance(Locale.GERMANY).parse("1.234,56")` | **Valid output:** `1234.56` | German separators parsed. |
| `NumberFormat.getNumberInstance(Locale.US).parse("123abc")` | **Valid output:** `123` (as `Long`) | Parses numeric prefix; trailing chars ignored. |
| `NumberFormat.getNumberInstance(Locale.US).parse("abc")` | **Checked Exception** | Throws `ParseException` at runtime when invoked; must handle/declare. |
| `NumberFormat.getNumberInstance(Locale.US).parse("abc")` without try/throws | **Compiler Error** | Checked `ParseException` unreported. |
| `DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.US).format(LocalDate.of(2025, 3, 7))` | **Valid output:** `March 7, 2025` | US month name with pattern order. |
| `DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.GERMANY).format(LocalDate.of(2025, 3, 7))` | **Valid output:** `März 7, 2025` | German month name with pattern order. |
| `LocalDate.parse("March 7, 2025", DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.US))` | **Valid output:** `2025-03-07` | Localized text parsed with matching formatter locale. |
| `LocalDate.parse("not a date", DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.US))` | **Runtime Exception** | `DateTimeParseException`. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Creating and Inspecting Locales
```java
import java.util.Locale;

public class LocaleBasicsDemo {
    @SuppressWarnings("deprecation")
    public static void main(String[] args) {
        Locale us = Locale.US;
        System.out.println(us); // en_US
        System.out.println(us.getLanguage()); // en
        System.out.println(us.getCountry()); // US
        System.out.println(us.toLanguageTag()); // en-US

        Locale fromTag = Locale.forLanguageTag("fr-CA");
        System.out.println(fromTag); // fr_CA

        Locale fromBuilder = new Locale.Builder()
            .setLanguage("en")
            .setRegion("GB")
            .build();
        System.out.println(fromBuilder); // en_GB

        Locale legacy = new Locale("es", "MX");
        System.out.println(legacy); // es_MX

        System.out.println(Locale.ROOT.toString().length()); // 0
        System.out.println(Locale.ROOT.toLanguageTag()); // und

        System.out.println(Locale.US.equals(Locale.forLanguageTag("en-US"))); // true

        try {
            new Locale.Builder().setLanguage("en_US").build();
        } catch (java.util.IllformedLocaleException e) {
            System.out.println("invalid locale syntax"); // invalid locale syntax
        }
    }
}
```

### B. Default Locale and Categories
```java
import java.util.Locale;

public class DefaultLocaleDemo {
    public static void main(String[] args) {
        Locale original = Locale.getDefault();
        try {
            Locale.setDefault(Locale.US);
            System.out.println(Locale.getDefault()); // en_US
            System.out.println(Locale.getDefault(Locale.Category.FORMAT)); // en_US
            System.out.println(Locale.getDefault(Locale.Category.DISPLAY)); // en_US

            Locale.setDefault(Locale.Category.FORMAT, Locale.GERMANY);
            System.out.println(Locale.getDefault()); // en_US (global unchanged)
            System.out.println(Locale.getDefault(Locale.Category.FORMAT)); // de_DE
            System.out.println(Locale.getDefault(Locale.Category.DISPLAY)); // en_US

            Locale.setDefault(Locale.FRANCE);
            System.out.println(Locale.getDefault()); // fr_FR
            System.out.println(Locale.getDefault(Locale.Category.FORMAT)); // fr_FR
            System.out.println(Locale.getDefault(Locale.Category.DISPLAY)); // fr_FR
        } finally {
            Locale.setDefault(original);
        }
    }
}
```

### C. Locale-Sensitive Number Formatting and Parsing
```java
import java.text.NumberFormat;
import java.text.ParseException;
import java.util.Locale;

public class NumberFormatDemo {
    public static void main(String[] args) {
        NumberFormat usNumber = NumberFormat.getNumberInstance(Locale.US);
        NumberFormat deNumber = NumberFormat.getNumberInstance(Locale.GERMANY);

        System.out.println(usNumber.format(1234567.89)); // 1,234,567.89
        System.out.println(deNumber.format(1234.56)); // 1.234,56

        System.out.println(NumberFormat.getIntegerInstance(Locale.US).format(1234.56)); // 1,235
        System.out.println(NumberFormat.getPercentInstance(Locale.US).format(0.256)); // 26%

        try {
            Number usValue = usNumber.parse("1,234.56");
            Number deValue = deNumber.parse("1.234,56");
            Number prefixValue = usNumber.parse("123abc");
            Number percentValue = NumberFormat.getPercentInstance(Locale.US).parse("25%");

            System.out.println(usValue); // 1234.56
            System.out.println(deValue); // 1234.56
            System.out.println(prefixValue); // 123
            System.out.println(percentValue); // 0.25
        } catch (ParseException e) {
            System.out.println("parse failed");
        }

        try {
            usNumber.parse("abc");
        } catch (ParseException e) {
            System.out.println("unparseable"); // unparseable
        }
    }
}
```

### D. Currency Formatting
```java
import java.text.NumberFormat;
import java.util.Locale;

public class CurrencyFormatDemo {
    public static void main(String[] args) {
        NumberFormat usCurrency = NumberFormat.getCurrencyInstance(Locale.US);
        System.out.println(usCurrency.format(1234.5)); // $1,234.50

        NumberFormat germanCurrency = NumberFormat.getCurrencyInstance(Locale.GERMANY);
        System.out.println(germanCurrency.format(1234.5));
        // German output uses comma decimals, dot grouping, and euro after the amount:
        // 1.234,50 € (with a non-breaking space before the currency symbol)
    }
}
```

### E. Localized Date/Time Formatting and Parsing
```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.Locale;

public class DateTimeLocalizationDemo {
    public static void main(String[] args) {
        LocalDate date = LocalDate.of(2025, 3, 7);

        DateTimeFormatter us = DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.US);
        DateTimeFormatter de = DateTimeFormatter.ofPattern("MMMM d, yyyy", Locale.GERMANY);

        System.out.println(us.format(date)); // March 7, 2025
        System.out.println(de.format(date)); // März 7, 2025

        LocalDate parsed = LocalDate.parse("March 7, 2025", us);
        System.out.println(parsed); // 2025-03-07

        DateTimeFormatter deOrder = DateTimeFormatter.ofPattern("d. MMMM yyyy", Locale.GERMANY);
        System.out.println(deOrder.format(date)); // 7. März 2025
        System.out.println(LocalDate.parse("7. März 2025", deOrder)); // 2025-03-07

        System.out.println(DateTimeFormatter.ISO_LOCAL_DATE.format(date)); // 2025-03-07
    }
}
```
