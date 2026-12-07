---
outline: deep
title: Custom Languages - 5.x
description: Learn how to register custom language formulas, extend existing languages, and overwrite suffixes in Short Number
---

# Custom Languages
Learn how to register a custom language formula, extend an existing language with different suffixes, and overwrite translations.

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
