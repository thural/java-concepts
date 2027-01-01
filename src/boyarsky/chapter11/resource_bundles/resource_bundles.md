# Resource Bundles (OCP Java SE 21 | 1Z0-830)

**Chapter 11: Exceptions, Localization, and Formatting** | Scope: `.properties` resource bundles, `ResourceBundle` lookup/fallback, `ListResourceBundle`, missing-key behavior, and localized message formatting.

---

## 1. Core Concepts & Exam Rules

### A. Resource Bundles and Properties Files
* A **resource bundle** is a named collection of locale-specific key/value entries loaded from the classpath.
* **Base name:** a fully qualified classpath name without a locale suffix, such as `Messages` or `com.example.Messages`. Files for `com.example.Messages` live under `com/example/` on the classpath:
  ```text
  Messages.properties              (base/root)
  Messages_fr.properties           (French language)
  Messages_fr_CA.properties        (French, Canada)
  Messages_en_US.properties        (English, United States)
  Messages_en_US_WIN.properties    (variant; uncommon on exam)
  ```
* Naming convention: language code lowercase, country code uppercase, optional variant appended. The base file has no suffix.
* `.properties` format:
  * `key=value` or `key: value`
  * `#` or `!` starts a comment line
  * leading/trailing whitespace around keys and values is normally trimmed
  * values loaded by `PropertyResourceBundle` are `String` objects
  * Java 9+ reads `.properties` resource bundles as UTF-8 by default; `\uXXXX` escapes are portable and work on all versions (for example `caf\u00E9`).
* Resource bundles must be locatable from the runtime classpath; a file in the wrong directory/package or with the wrong base name causes `MissingResourceException`.
* `ResourceBundle` is abstract. Use `ResourceBundle.getBundle(baseName, locale)` (or the default-locale overload) rather than constructing it directly.
* `PropertyResourceBundle` is the implementation used for `.properties` files; `ListResourceBundle` is the usual base class for Java class-based bundles.

### B. Lookup and Fallback Algorithm
* `ResourceBundle.getBundle("Messages")` uses `Locale.getDefault()`.
* `ResourceBundle.getBundle("Messages", locale)` uses the explicit requested locale.
* **Candidate lookup order (simple language/country form):**
  1. Requested locale hierarchy from most specific to least specific:
     * `base_lang_COUNTRY_variant`
     * `base_lang_COUNTRY`
     * `base_lang`
  2. If no bundle is found for the requested locale, try the default locale hierarchy in the same order:
     * `base_defaultLang_defaultCountry`
     * `base_defaultLang`
  3. Finally, try the base bundle `base` (no suffix).
* **Parent fallback for keys:** If a bundle is found for `Messages_fr_CA`, missing keys are looked up in its parent `Messages_fr`, then in the base `Messages` bundle. If only `Messages_fr` exists for requested `fr_CA`, that bundle is used and its parent is the base.
* **Important default-locale trap:** Once a bundle for the requested locale is found (for example `Messages_de_DE`), missing keys fall back through that bundle’s parent chain (`Messages_de`, then base), **not** through `Messages_en_US` from the default locale. The default locale is consulted to find a bundle only when the requested locale candidates produce no bundle.
* **Base fallback is last:** If no requested-locale bundle exists but a default-locale bundle (for example `Messages_en_US`) exists, the default-locale bundle is chosen before the base bundle.
* **Base file not strictly required when an exact locale bundle exists:** If `Only_fr.properties` exists and you request `Locale.FRANCE`, the lookup succeeds without `Only.properties`; requesting an unsupported locale then has no bundle and throws `MissingResourceException`.
* `Locale.ROOT` requests the base/root bundle.
* `getBundle` loads/caches bundles; `ResourceBundle.clearCache()` exists for clearing cached bundles when needed.
* If both a class-based bundle and a `.properties` bundle exist for the same candidate, the class-based bundle takes precedence in the default lookup.

### C. Accessing Bundle Entries
| Method | Behavior |
| :--- | :--- |
| `getString(String key)` | Returns the value as `String`; throws `ClassCastException` if the found object is not a `String`. |
| `getStringArray(String key)` | Returns a `String[]`; throws `ClassCastException` if the value is not a `String[]`. |
| `getObject(String key)` | Returns the value as `Object` (allows arrays, numbers, etc. from class bundles). |
| `containsKey(String key)` | Returns `true` if the key exists in this bundle **or any parent bundle**. |
| `keySet()` | Returns the union of keys from this bundle and its parent bundles. |
| `getLocale()` | Returns the actual locale of the loaded bundle (for example `fr` when `Messages_fr` was selected). |
| `getBaseBundleName()` | Returns the base name used to load the bundle (for example `Messages`). |
| `getKeys()` | Legacy `Enumeration<String>` of keys; `keySet()` is preferred. |

* Any missing key throws unchecked `MissingResourceException`, whether the key is absent from the bundle and all parents.
* `MissingResourceException` has `getKey()` and `getClassName()` methods identifying the missing key/class when available.
* `containsKey`/`keySet` include inherited parent entries because resource bundles use parent chaining for fallback.

### D. Class-Based Bundles with `ListResourceBundle`
* `ListResourceBundle` is an abstract `ResourceBundle` subclass; override:
  ```java
  protected Object[][] getContents()
  ```
* Return an array of two-element arrays: `{ key, value }`. Keys must be `String`s; values may be any object (`String`, `String[]`, `Integer`, etc.).
* The class name must be the base name plus locale suffix (for example `AppMessages`, `AppMessages_fr`, `AppMessages_fr_CA`), must be public, and must have a public no-argument constructor; it must be on the classpath.
* Class-based bundles are useful for non-string values or computed values. Property-based bundles return values as strings only.
* Calling `getString` on a class-bundle entry holding an array or `Integer` throws `ClassCastException`; use `getObject`/`getStringArray` with the correct expected type.
* Custom `ResourceBundle` subclasses can instead override `handleGetObject(String)` and `getKeys()`; `ListResourceBundle` is the standard convenient form for exam questions.

### E. Formatting Localized Messages with `MessageFormat`
* Resource bundle strings often contain placeholders such as `{0}`, `{1}`, `{1,number}`, `{1,number,currency}`, or `{0,date}`.
* `MessageFormat.format(pattern, args...)` is a static convenience that uses the default locale.
* `new MessageFormat(pattern, locale).format(args)` formats with an explicit locale and accepts an `Object[]` (or varargs overload on `format` since Java 5? `format(Object)` and `format(Object[], StringBuffer, FieldPosition)` exist; use `format(new Object[]{...})` for clarity).
* Examples:
  * `MessageFormat.format("Hello, {0}!", "Ada")` -> `Hello, Ada!`
  * `new MessageFormat("Total: {1,number,currency}", Locale.US).format(new Object[] {"Ada", 1234.5})` -> `Total: $1,234.50`
* In `MessageFormat` patterns, a single quote `'` starts a quoted literal; double it (`''`) to emit a literal apostrophe.
* Invalid patterns (for example unmatched braces) throw unchecked `IllegalArgumentException`.
* `MessageFormat` itself is not thread-safe; create a new instance per use or synchronize access if sharing across threads.

---

### F. Compiler Error vs. Runtime Exception vs. Valid Output Matrix

*Assume the base name `Messages` with default locale `Locale.US` and these bundles unless noted:*
```properties
# Messages.properties
greeting=Hello
baseOnly=base
shared=base-shared

# Messages_fr.properties
greeting=Bonjour
frOnly=fr
shared=fr-shared

# Messages_fr_CA.properties
greeting=Allo

# Messages_en_US.properties
greeting=Howdy
usOnly=us
```

| Scenario | Outcome | Exact Reason / Behavior |
| :--- | :--- | :--- |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getString("greeting")` | **Valid output:** `Bonjour` | `Messages_fr` selected for `fr_FR`. |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getString("baseOnly")` | **Valid output:** `base` | Missing key falls back to parent base bundle. |
| `ResourceBundle.getBundle("Messages", Locale.CANADA_FRENCH).getString("greeting")` | **Valid output:** `Allo` | Exact `Messages_fr_CA` bundle. |
| `ResourceBundle.getBundle("Messages", Locale.CANADA_FRENCH).getString("shared")` | **Valid output:** `fr-shared` | `fr_CA` parent is `fr`, which overrides base for `shared`. |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getLocale()` | **Valid output:** `fr` | Actual loaded bundle is `Messages_fr`, not requested `fr_FR`. |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getBaseBundleName()` | **Valid output:** `Messages` | Base bundle name retained. |
| `ResourceBundle.getBundle("Messages", Locale.US).getString("greeting")` | **Valid output:** `Howdy` | Exact `Messages_en_US` bundle. |
| `ResourceBundle.getBundle("Messages", Locale.ROOT).getString("greeting")` | **Valid output:** `Hello` | Root/base bundle requested. |
| `ResourceBundle.getBundle("Messages", Locale.JAPAN).getString("greeting")` | **Valid output:** `Howdy` | No `ja`/`ja_JP` bundle; default `en_US` bundle selected before base. |
| With default locale `Locale.FRANCE`, `getBundle("Messages", Locale.GERMANY).getString("greeting")` | **Valid output:** `Bonjour` | No `de` bundle; default `fr` bundle selected. |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getString("usOnly")` | **Runtime Exception** | `MissingResourceException`; default `en_US` bundle is not consulted after `fr` bundle is found. |
| `ResourceBundle.getBundle("Messages", Locale.FRANCE).getString("unknown")` | **Runtime Exception** | `MissingResourceException` for missing key. |
| `ResourceBundle.getBundle("NoSuchBundle", Locale.US)` | **Runtime Exception** | `MissingResourceException` for missing bundle. |
| `getBundle("Messages", Locale.FRANCE).containsKey("baseOnly")` | **Valid output:** `true` | Parent/base keys included. |
| `new TreeSet<>(getBundle("Messages", Locale.FRANCE).keySet())` | **Valid output:** `[baseOnly, frOnly, greeting, shared]` | Union of bundle + parent keys (sorted here for deterministic display). |
| `getBundle("Only", Locale.FRANCE)` when only `Only_fr.properties` exists | **Valid (loads bundle)** | Exact locale-specific bundle does not require base file. |
| `getBundle("Only", Locale.GERMANY)` when only `Only_fr.properties` exists (default US) | **Runtime Exception** | No matching locale and no base bundle; `MissingResourceException`. |
| `getObject("greeting").getClass()` on property bundle | **Valid output:** `class java.lang.String` | `.properties` values are strings. |
| `getStringArray("greeting")` on property bundle | **Runtime Exception** | `ClassCastException`; value is a `String`, not `String[]`. |
| `getString("colors")` on `ListResourceBundle` storing `String[]` | **Runtime Exception** | `ClassCastException`; use `getStringArray`. |
| `getStringArray("colors")` on `ListResourceBundle` storing `String[] {"red","blue"}` | **Valid output:** `[red, blue]` | Correct typed accessor. |
| `getString("greeting")` on `.properties` bundle with UTF-8 `café` | **Valid output:** `café` | Java 9+ UTF-8 property bundle support. |
| `new ResourceBundle()` | **Compiler Error** | `ResourceBundle` is abstract; cannot instantiate. |
| `MessageFormat.format("Hello, {0}!", "Ada")` | **Valid output:** `Hello, Ada!` | Static formatting uses default locale. |
| `new MessageFormat("Total: {1,number,currency}", Locale.US).format(new Object[]{"Ada", 1234.5})` | **Valid output:** `Total: $1,234.50` | Locale-aware currency placeholder. |
| `new MessageFormat("{0", Locale.US)` (or `format`) | **Runtime Exception** | `IllegalArgumentException` for unmatched brace. |

---

## 2. Code Snippets & Edge-Case Examples

### A. Loading a Properties Bundle and Parent Fallback
```java
import java.util.Locale;
import java.util.MissingResourceException;
import java.util.ResourceBundle;

/*
Place these files on the classpath:

Messages.properties:
greeting=Hello
baseOnly=base

Messages_fr.properties:
greeting=Bonjour
frOnly=fr
*/
public class ResourceBundleBasicsDemo {
    public static void main(String[] args) {
        ResourceBundle fr = ResourceBundle.getBundle("Messages", Locale.FRANCE);

        System.out.println(fr.getClass().getSimpleName()); // PropertyResourceBundle
        System.out.println(fr.getBaseBundleName()); // Messages
        System.out.println(fr.getLocale()); // fr
        System.out.println(fr.getString("greeting")); // Bonjour
        System.out.println(fr.getString("frOnly")); // fr
        System.out.println(fr.getString("baseOnly")); // base

        System.out.println(fr.containsKey("baseOnly")); // true
        System.out.println(fr.getObject("greeting").getClass().getSimpleName()); // String

        try {
            fr.getString("missingKey");
        } catch (MissingResourceException e) {
            System.out.println(e.getKey()); // missingKey
        }
        // Output:
        // PropertyResourceBundle
        // Messages
        // fr
        // Bonjour
        // fr
        // base
        // true
        // String
        // missingKey
    }
}
```

### B. Requested Locale, Default Locale, and Base Bundle Fallback
```java
import java.util.Locale;
import java.util.ResourceBundle;

/*
Messages.properties:       greeting=base
Messages_en_US.properties: greeting=hello-us
Messages_fr.properties:    greeting=bonjour
*/
public class ResourceBundleFallbackDemo {
    public static void main(String[] args) {
        Locale original = Locale.getDefault();
        try {
            Locale.setDefault(Locale.US);

            ResourceBundle frCa = ResourceBundle.getBundle("Messages", Locale.CANADA_FRENCH);
            System.out.println(frCa.getString("greeting")); // bonjour

            ResourceBundle de = ResourceBundle.getBundle("Messages", Locale.GERMANY);
            System.out.println(de.getString("greeting") + " " + de.getLocale());
            // hello-us en_US

            ResourceBundle root = ResourceBundle.getBundle("Messages", Locale.ROOT);
            System.out.println(root.getString("greeting")); // base
            System.out.println(root.getLocale().equals(Locale.ROOT)); // true
        } finally {
            Locale.setDefault(original);
        }
    }
}
```

### C. Missing Keys and Bundles
```java
import java.util.Locale;
import java.util.MissingResourceException;
import java.util.ResourceBundle;

public class ResourceBundleErrorsDemo {
    public static void main(String[] args) {
        try {
            ResourceBundle.getBundle("NoSuchBaseName", Locale.US);
        } catch (MissingResourceException e) {
            System.out.println("bundle missing"); // bundle missing
            System.out.println("key=[" + e.getKey() + "]"); // key=[] when the bundle itself is missing
        }

        ResourceBundle rb = ResourceBundle.getBundle("Messages", Locale.FRANCE);
        try {
            rb.getString("notThere");
        } catch (MissingResourceException e) {
            System.out.println(e.getKey()); // notThere
        }
    }
}
```

### D. Class-Based Bundle (`ListResourceBundle`)
```java
/*
Separate source files on the classpath:

AppMessages.java:
import java.util.ListResourceBundle;
public class AppMessages extends ListResourceBundle {
    protected Object[][] getContents() {
        return new Object[][] {
            {"greeting", "Hello"},
            {"colors", new String[] {"red", "blue"}},
            {"count", 3}
        };
    }
}

AppMessages_fr.java:
import java.util.ListResourceBundle;
public class AppMessages_fr extends ListResourceBundle {
    protected Object[][] getContents() {
        return new Object[][] {
            {"greeting", "Bonjour"}
        };
    }
}
*/
import java.util.Arrays;
import java.util.Locale;
import java.util.ResourceBundle;
import java.util.TreeSet;

public class ListResourceBundleDemo {
    public static void main(String[] args) {
        ResourceBundle fr = ResourceBundle.getBundle("AppMessages", Locale.FRANCE);

        System.out.println(fr.getClass().getName()); // AppMessages_fr
        System.out.println(fr.getString("greeting")); // Bonjour
        System.out.println(Arrays.toString(fr.getStringArray("colors"))); // [red, blue]
        System.out.println(fr.getObject("count").getClass().getSimpleName()); // Integer
        System.out.println(new TreeSet<>(fr.keySet())); // [colors, count, greeting]

        try {
            fr.getString("colors");
        } catch (ClassCastException e) {
            System.out.println("wrong accessor"); // wrong accessor
        }
    }
}
```

### E. Formatting Localized Messages with `MessageFormat`
```java
import java.text.MessageFormat;
import java.util.Locale;

public class MessageFormatDemo {
    public static void main(String[] args) {
        System.out.println(MessageFormat.format("Hello, {0}!", "Ada"));
        // Hello, Ada!

        MessageFormat mf = new MessageFormat(
            "Hello, {0}! Total: {1,number,currency}",
            Locale.US
        );
        System.out.println(mf.format(new Object[] {"Ada", 1234.5}));
        // Hello, Ada! Total: $1,234.50

        MessageFormat repeated = new MessageFormat("{0} + {0} = {1}", Locale.US);
        System.out.println(repeated.format(new Object[] {"x", 2}));
        // x + x = 2

        try {
            new MessageFormat("{0", Locale.US).format(new Object[] {"x"});
        } catch (IllegalArgumentException e) {
            System.out.println("invalid pattern"); // invalid pattern
        }
    }
}
```
