---
outline: deep
title: Languages - 5.x
description: Learn how to select a language, pass a language per call, and work with locale variants in Short Number
---

# Languages
Learn how to select a language, use per-call languages, normalize locale variants, and reset language state.

To add custom languages or customize suffixes, see [Custom Languages](/configuration/custom-languages).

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

## Reset to Defaults
Use `Lang::resetToDefaults()` to reset the language, overwrites, and languages added with `Lang::register()` or `Lang::extend()` to their default values. The language will be `en` (English), and overwrites will be an empty array.

```php
use Serhii\ShortNumber\Lang;

Lang::resetToDefaults();
```

See [Formatting](/configuration/formatting#lock-the-configuration) for more details on locking, and [Long-running Workers](/workers) for a complete boot and per-request setup.
