at\peekaboo\Makesmessages
=========================
A default `HasMessages` implementation.

static methods
--------------
- ### MakesMessages::messageBundle()
  ```
  public static messageBundle() : ResourceBundle
  ```
  Gets a default/fallback ICU Resource Bundle for the class.
  This will build a Bundle from the `MESSAGES` class const, if defined.
  - **Throws** `MessageException` MessageError::BadMessages: If `MESSAGES` is defined, but is not an array of message formats.
  - **Returns** `ResourceBundle` on success.

instance methods
----------------
- ### HasMessages::makeMessage()
  ```
  public makeMessage( string $key, array $context = [], string $locale = null ) : string
  ```
  Builds a message from the given key and context, if a matching format is found.
  - **parameters**:
    - string `$key`: Message identifier. This is a dot-delimited path for the message format to look up.
    - array `$context`: Formatting context, in key:value format. Non-scalar values will be encoded if possible.
    - string `$locale`: The locale to use for formatting. If omitted, uses the MessagyRegistry's default local.
  - **Throws** `MessageException` MessageError::NoMessages: If no matching message is found for the given key.
  - **Throws** `MessageException` MessageError::NotAMessage: If the given key is found but is not a formatting string.
  - **Returns** `string`: A formatted message on success.