at\peekaboo\MessageRegistry
===========================

static properties
-----------------
- ### MessageRegistry::$defaultLocale
  ```
  string $defaultLocale
  ```
  The locale to use if none is provided to `message()` or `messageFrom()`.
  Note, no validation is performed on the value set.

static methods
--------------
- ### MessageRegistry::localize()
  ```
  public static localize( string $locale, ResourceBundle $messages ) : void
  ```
  Sets up a resource bundle for a given locale.
  - **parameters**:
    - string `$locale`: Preferred locale for these messages
    - ResourceBundle `$messages`: Message format patterns

- ### MessageRegistry::message()
  ```
  public static message( string $key, array $context, string $locale = null ) : ? string
  ```
  Looks up and formats the message identified by key, using the given locale and context.
  - **parameters**:
    - string `$key`: Message identifier. This is a dot-delimited path for the message format to look up.
    - array `$context`: Formatting context, in key:value format. Non-scalar values will be encoded if possible.
    - ? string `$locale`: Target message locale
  - **Throws** `MessageException` MessageError::FormatFailed: On failure
  - **Returns** `string` | `null`: Formatted message on success; or null if message format is not found

- ### MessageRegistry::messageFrom()
  ```
  public static message( ResourceBundle $messages, string $key, array $context, string $locale = null ) : ? string
  ```
  Looks up and formats the message identified by key, using the given locale and context, from the given bundle of messages.

  This method is the same as `::message()`, but does not look in the message registry; it only uses the given bundle.
  - **parameters**:
    - ResourceBundle `$messages`: The messages bundle to look up format from
    - string `$key`: Message identifier. This is a dot-delimited path for the message format to look up.
    - array `$context`: Formatting context, in key:value format. Non-scalar values will be encoded if possible.
    - ? string `$locale`: Target message locale
  - **Throws** `MessageException` MessageError::FormatFailed: On failure
  - **Returns** `string` | `null`: Formatted message on success; or null if message format is not found