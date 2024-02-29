Making Messages Available
=========================

setting up the registry
-----------------------

The `MessageRegistry` is a centralized collection of resource bundles to be made available to your application.
During your startup phase, you should set the default locale and register any bundles that are needed.
```php
use at\peekaboo\MessageRegistry;

MessageRegistry::$defaultLocale = "en_US";

// @see https://php.net/ResourceBundle.__construct
$messages = new ResourceBundle($locale, $bundle);
MessageRegistry::register($messages);
```

Messages can be organized in groups, for example, to allow the usage of specific bundles for specific messages.
This can make lookups more efficient (i.e., because you're no longer searching all bundles), and prevent key collisions (e.g., between different modules).
The use of group names is especially recommended for libraries, plugins, etc. intended for use in other projects.
```php
$specialMessages = new ResourceBundle($locale, $specializedBundle);
MessageRegistry::register($specialMessages, "special");
```

adding messages to classes
--------------------------

While the MessageRegistry can be used ad-hoc, the recommended approach is to make your classes implement `HasMessages`.
This allows messages to be more clearly defined and streamlines usage.
```php
use at\peekaboo\ {
  HasMessages,
  MakesMessages
};

class Foo implements HasMessages {
  use MakesMessages;

  public const HELLO_WORLD = "hello-world";
  public const GOODBYE_SWEET_PRINCE = "goodbye.sweet-prince";
}

echo (new Foo())->makeMessage(Foo::HELLO_WORLD);
// looks up format from the registry and presumably outputs something like "hello, world!"
```
The use of consts is not required, but can clarify intent, help with static analysis, and reduce the chance of typos.

adding default messages
-----------------------

`HasMessages` classes can provide their own "fallback" messages, for use when a matching message format is not found in the registry.
These are defined as a class const `MESSAGES`, which is expected to be an array of message formats structured like a ResourceBundle.
```php
class Bar implements HasMessages {
  use MakesMessages;

  public const MESSAGE_MY_OWN_MESSAGE = "my-own.message";
  public const MESSAGES = [
    "my-own" => [
      "message" => "well, hello there"
    ]
  ];
}

echo (new Bar())->makeMessage(Bar::MY_OWN_MESSAGE);
// assuming `my-own.message` is not found in any registered bundle, outputs "well, hello there"
```

adding context
--------------

Of course, one of the biggest benefits of using ICU message formatting is the ability to add context to your messages. 
If you have the `intl` extension enabled, your messages can include `{tokens}` for simple interpolation, formatting instructions, or complex expressions.
```php
class Baz implements HasMessages {
  use MakesMessages;

  public const WELCOME = "welcome";
  public const MESSAGES = [
    "welcome" => "welcome to the {place}, we've got fun and games"
  ];
}

echo (new Baz())->makeMessage(Baz::WELCOME, ["place" => "jungle"]);
// outputs "welcome to the jungle, we've got fun and games"
```
@see [ICU documentation](https://unicode-org.github.io/icu/userguide/format_parse/messages/) for more details and how to build more complex formats.

specifying locale and narrowing format lookups
----------------------------------------------

If you want to format a particular message using a local other than the registry's default locale, you can pass it along as the third argument to `makeMessage()`:
```php
echo (new Baz())->makeMessage(Baz::WELCOME, ["place" => "jungle"], "pt_PT");
```

The fourth argument is the bundle group to restrict lookup to - e.g., if you've registered a particular bundle with a name and want to use those formats specifically. Peekaboo will still fall back on the default group if the message is not found.
```php
echo (new Baz())->makeMessage(Baz::WELCOME, ["place" => "jungle"], "pt_PT", "special");
```

Usage Without the `intl` Extension
==================================

Peekaboo can still provide basic message interpolation if the `intl` extension is not available, with the limitation that formatting instructions and complex expressions are ignored. This can result in "ugly" messages if you're not careful about what formats and context values are used. If you need these features, you should ensure that the `intl` extension is available.

A good compromise approach is to use ICU bundles when `intl` is available, and rely on defining fallback `MESSAGES` (with simpler formats) for when it is not - e.g., your `MESSAGES` should not include things like `{when, date, medium}` or `{count, plural, offset:1 ...}` or `{status, select, pending { ... } ...}` and so on. Peekaboo will try to "eat" these extra instructions, but this might not always work (and might not result in a sensible message even when it does).