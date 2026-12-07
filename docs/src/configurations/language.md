---
outline: deep
title: Language Configurations - 5.x
description: Learn how to configure Short Number library in your application for a particular language
---

# Configure Language
Learn how to select a language, add a custom formula, and customize suffixes.

## Change Language
Call `Lang::set()` to select a registered language. English is used by default.

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::set('ru');

echo Number::short(2000); // output: "2тыс"
```

To get the active language, use `Lang::current()`, which returns the two-letter language code:

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru');

echo Lang::current(); // output: "ru"
```

Unknown languages throw `LanguageNotFoundException`. See [Error Handling](/error-handling) for the full list of exceptions.

## Per-call Language
Pass a language code as the second argument to `Number::short()` to use it for that call only. The active language stays unchanged:

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

echo Number::short(1_893_234, 'ru'); // output: "1млн"
echo Number::short(12_345, 'zh'); // output: "1.2万"

echo Lang::current(); // output: "en"
```

This is also how you use another language after `configureOnce()` has locked language changes.

## Locale Variants
`Lang::set()`, `Lang::register()`, `Lang::extend()`, `Lang::overwrite()`, `Lang::setOverwrites()` and `Number::short()` accept common locale formats and normalize them to the two-letter language code. Everything after `-` or `_` is ignored, so region and script are dropped.

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru-RU');      // same as Lang::set('ru')
Lang::set('en_US');      // same as Lang::set('en')
Lang::set('RU');         // same as Lang::set('ru')
Lang::set('zh-Hans-CN'); // same as Lang::set('zh')

echo Lang::current(); // output: "zh"
```

This is handy when a framework or the `Accept-Language` header gives you a full locale string:

```php
use Serhii\ShortNumber\Lang;

Lang::set($request->getPreferredLanguage()); // "en-US" becomes "en"
```

Overwrites are stored under the normalized code as well, so `Lang::overwrite('ru-RU', [...])` applies the same overwrites as `Lang::overwrite('ru', [...])`.

:::warning Malformed Language Codes
Malformed codes throw `InvalidArgumentException`. A valid code starts with two letters, followed by nothing, `-`, or `_`.
:::

## Register a Language
Use `Lang::register()` to add a language formula. Registration does not select the language, so call `Lang::set()` afterward or pass the code to `Number::short()`.

```php
use Serhii\ShortNumber\FormulaRule;
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::register('xx', [
    new FormulaRule(inputDigits: 4, integerDigits: 1, suffix: 'K'),
    new FormulaRule(inputDigits: 5, integerDigits: 2, suffix: 'K'),
    new FormulaRule(inputDigits: 6, integerDigits: 3, suffix: 'K'),
    new FormulaRule(inputDigits: 7, integerDigits: 1, suffix: 'M'),
    new FormulaRule(inputDigits: 8, integerDigits: 2, suffix: 'M'),
    new FormulaRule(inputDigits: 9, integerDigits: 3, suffix: 'M'),
]);

Lang::set('xx');

echo Number::short(1_500); // output: "1K"
echo Number::short(1_500_000); // output: "1M"
```

Registering a built-in code such as `en` replaces the built-in formula for that language. Registering the same code twice throws `LanguageAlreadyExistsException`.

If you only need different suffixes based on an existing language, use `Lang::extend()` described below instead of writing a full formula.

A formula only works for the digit counts it defines. If a number has no matching rule, `Number::short()` throws `MissingRuleException`. See [Contribute Locale](/contribute) for details about `FormulaRule` and `significantDigits`.

## Extend a Language
Use `Lang::extend()` when a language only needs different suffixes. It copies the formula from an existing language and replaces the suffixes you pass. This is the closest replacement for the old `Lang::set('xx', [...])` custom language API:

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::extend('de', from: 'en', suffixes: [
    'k' => ' Tsd.',
    'm' => ' Mio.',
]);

echo Number::short(1000, 'de'); // output: "1 Tsd."
echo Number::short(2_000_000, 'de'); // output: "2 Mio."
echo Number::short(3_000_000_000, 'de'); // output: "3b"
```

The base language can be built-in or registered with `register()` or `extend()`. Suffixes that are not replaced keep the base language's value, and `significantDigits` is preserved. Extension does not inherit the base language's overwrites.

The target language must not exist yet (neither built-in nor registered), or `LanguageAlreadyExistsException` is thrown. To override a built-in language's formula, use `Lang::register()`, or use `Lang::overwrite()` to customize its suffixes.

## Overwrite Translations
To customize suffixes on an existing language, there are two methods. Both throw `LanguageNotFoundException` for unregistered languages and `InvalidArgumentException` when a suffix is not used by that language.

### Merge Overwrites for One Language
`Lang::overwrite()` changes suffixes for one language and keeps overwrites for other languages and other suffixes of the same language. On duplicate keys, the later call wins.

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::overwrite('en', ['k' => 'kilo']);
Lang::overwrite('ru', ['тыс' => ' тысяч']);

echo Number::short(1000); // output: "1kilo"
echo Number::short(2000, 'ru'); // output: "2 тысяч"
```

Passing an empty array does nothing after validating the language.

### Replace All Overwrites
`Lang::setOverwrites()` replaces every language's overwrites, not just the languages in the given map. Call it once with the complete set, or use `Lang::overwrite()` for incremental changes.

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::overwrite('en', ['k' => 'kilo']);

Lang::setOverwrites([
    'ru' => ['тыс' => ' тыс.'],
]);

echo Number::short(1000, 'en'); // output: "1k"
echo Number::short(2000, 'ru'); // output: "2 тыс."
```

Passing `[]` clears all overwrites.

You can also overwrite suffixes of a registered custom language:

```php
use Serhii\ShortNumber\FormulaRule;
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::register('xx', [
    new FormulaRule(inputDigits: 4, integerDigits: 1, suffix: 'K'),
]);

Lang::overwrite('xx', ['K' => 'kilo']);

echo Number::short(1_500, 'xx'); // output: "1kilo"
```

All language sets live in the [`/sets`](https://github.com/short-number/short-number/tree/master/sets) directory at the root of the project. There, you can find suffixes that you can override.

## Reset to Defaults
Use `Lang::resetToDefaults()` to reset the language, overwrites, and languages added with `Lang::register()` or `Lang::extend()` to their default values. The language will be `en` (English), and overwrites will be an empty array.

```php
use Serhii\ShortNumber\Lang;

Lang::resetToDefaults();
```

See [Output Configurations](/configurations/output#lock-the-configuration) for more details, and [Long-running Workers](/workers) for a complete boot and per-request setup.
