---
outline: deep
title: API Reference - 5.x
description: Reference for the public Short Number PHP API
---

# API Reference

## Number

### `Number::short()`
Formats an integer into a compact, human-readable string.

```php
Number::short(1_893_234); // "1m"
```

Pass a language code as the second argument to use that language for this call only:

```php
Number::short(1_893_234, 'ru'); // "1млн"
```

Every PHP `int` is supported, up to `PHP_INT_MAX`.

### `Number::configure()`
Applies an output configuration. It can be called multiple times until the configuration is locked.

```php
Number::configure(new Config(decimals: 1, upperCase: true));
```

### `Number::configureOnce()`
Applies an output configuration and locks it. It also locks `Lang::set()`, `Lang::register()`, `Lang::extend()`, `Lang::overwrite()`, `Lang::setOverwrites()` and `Lang::resetToDefaults()`. Later changes throw `LogicException`.

```php
Number::configureOnce(new Config(decimals: 1));
```

Use the second argument of `Number::short()` to select a language after the lock:

```php
Number::short(5_935_235, 'ru'); // "5.9млн"
```

## Language

### `Lang::set()`
Selects a registered language. It takes a single argument. Passing a second argument throws `BadMethodCallException`.

```php
Lang::set('ru');
```

Locale variants such as `ru-RU` and `en_US` are normalized to `ru` and `en`.

### `Lang::current()`
Returns the active two-letter language code.

```php
Lang::current(); // "en"
```

### `Lang::register()`
Registers a language formula without selecting it. Registering an existing code replaces its built-in formula. Registering the same code twice throws `LanguageAlreadyExistsException`. Use `Lang::extend()` when you only need different suffixes based on another language.

```php
use Serhii\ShortNumber\FormulaRule;
use Serhii\ShortNumber\Lang;

Lang::register('xx', [
    new FormulaRule(inputDigits: 4, integerDigits: 1, suffix: 'K'),
    new FormulaRule(inputDigits: 5, integerDigits: 2, suffix: 'K'),
    new FormulaRule(inputDigits: 6, integerDigits: 3, suffix: 'K'),
]);
```

### `Lang::extend()`
Registers a language by copying another language's formula and replacing some or all of its suffixes. It does not select the language. The base language can be built-in or registered with `register()` or `extend()`. Registering the target code twice throws `LanguageAlreadyExistsException`.

```php
Lang::extend('de', from: 'en', suffixes: [
    'k' => ' Tsd.',
    'm' => ' Mio.',
]);
```

Suffix keys must exist in the base formula or `InvalidArgumentException` is thrown. `significantDigits` is preserved, and the base language's overwrites are not inherited.

### `Lang::overwrite()`
Merges suffix overwrites for one language. Existing overwrites for other languages and other suffixes are kept.

```php
Lang::overwrite('en', ['k' => 'kilo']);
```

### `Lang::setOverwrites()`
Replaces all suffix overwrites across every language. Call it once with the complete map.

```php
Lang::setOverwrites([
    'en' => ['k' => 'kilo'],
    'ru' => ['тыс' => ' тысяч'],
]);
```

Passing `[]` clears all overwrites.

### `Lang::resetToDefaults()`
Resets the active language to English and clears all language overwrites and languages added with `Lang::register()` or `Lang::extend()`.

```php
Lang::resetToDefaults();
```

### `Lang::getOverwrites()`
Returns all overwrites as a map of language code to suffix map, or `[]` when none are set.

```php
Lang::getOverwrites();
```

### `Lang::getLangOverwrites()`
Returns overwrites for the active language, or `null` when the active language has none.

```php
Lang::getLangOverwrites();
```

## Formula

### `FormulaRule`
Describes how numbers with a given digit count are formatted. Used with `Lang::register()` and in the built-in sets.

```php
use Serhii\ShortNumber\FormulaRule;

new FormulaRule(
    inputDigits: 5,
    integerDigits: 2,
    suffix: 'k',
    significantDigits: 3,
);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `inputDigits` | `int` | Number of digits in the input matched by this rule |
| `integerDigits` | `int` | Digits kept before the decimal separator. Must be between `1` and `inputDigits` |
| `suffix` | `string` | Abbreviation appended to the formatted number |
| `significantDigits` | `int\|null` | Digits kept when `Config::decimals` is not set. Must be at least `1`. Defaults to `null` |

When `significantDigits` is smaller than `integerDigits`, the remaining integer positions are filled with zeros. For example, the Japanese set uses `integerDigits: 4` and `significantDigits: 2` to format `1_254_939_942_239_191` as `1200兆`.

## Exceptions
| Exception | When it is thrown |
| --- | --- |
| `InvalidArgumentException` | Malformed language code, unknown suffix, empty formula, duplicate `inputDigits`, or negative `Config::decimals` |
| `LanguageNotFoundException` | A language is not registered, including the base language passed to `Lang::extend()` |
| `LanguageAlreadyExistsException` | `Lang::register()` or `Lang::extend()` is called twice for the same language |
| `BadMethodCallException` | `Lang::set()` is called with a second argument |
| `LogicException` | Configuration or language state is changed after `configureOnce()` |
| `MissingRuleException` | A language formula has no rule for the number's digit count |

These exceptions extend `Serhii\ShortNumber\Exceptions\ShortNumberException`, which extends `RuntimeException`:

- `LanguageNotFoundException`
- `LanguageAlreadyExistsException`
- `MissingRuleException`
