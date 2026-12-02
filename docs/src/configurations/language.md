---
outline: deep
title: Language Configurations - 4.x
description: Learn how to configure Short Number library in your application for a particular language
---

# Language Configurations
Learn how to configure Short Number by changing language and overwriting translations.

## Change Language
For changing the language you want to call `set()` method once before calling other methods from this package.

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru');
```

To get the current active language you can use the `current()` method, which returns a string representing the current language code.

```php{5}
use Serhii\ShortNumber\Lang;

Lang::set('ru');

$lang = Lang::current();

echo $lang; // output: "ru"
```

## Locale Variants
`Lang::set()` accepts common locale formats and normalizes them to the two-letter language code. Everything after `-` or `_` is ignored, so region and script are dropped.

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

Overwrites are stored under the normalized code as well, so `Lang::set('ru-RU', [...])` applies the same overwrites as `Lang::set('ru', [...])`.

> [!WARNING]
> Malformed language codes fall back to English and trigger a deprecation notice. In `v5.0.0` they will throw `InvalidArgumentException` instead. A valid code starts with two letters followed by nothing, `-`, or `_`.

## Overwrite Translations
To customize existing or non-existing translations for a supported language, you can provide custom translations as the second argument to the `Lang::set()` method.

There are three approaches to overriding translations:

1. **Override the current language**: Applies changes to the active language in use. Omitting the second argument keeps any overwrites that were set earlier.
2. **Override a specific language**: Sets the overwrites for one or more languages at once. Keep in mind that `setOverwrites()` replaces all existing overwrites, not just the ones for the given languages.
3. **Add a custom language**: Calls `Lang::set('xx', [...])` with a language code that has no built-in set file. In that case, English abbreviation rules are used as the base and your translations are applied.

> [!WARNING]
> Calling `Lang::set('xx')` without overwrites does not create a custom language. A two-letter code with no built-in set throws an `Unsupported language 'xx'` exception when formatting starts. Provide overwrites to use a custom language.

::: code-group
```php [1. Overwrite Current]
use Serhii\ShortNumber\Lang;

Lang::set('en', overwrites: [
    'k' => 'kilo',
    'm' => 'mil',
    'b' => 'bil',
    't' => 'tril',
    'q' => 'quad',
]);
```

```php [2. Overwrite Specific]
use Serhii\ShortNumber\Lang;

Lang::setOverwrites([
    'en' => [
        'k' => 'kilo',
        'm' => 'mil',
        'b' => 'bil',
        't' => 'tril',
        'q' => 'quad',
    ],
]);
```

```php [3. Add Custom Language]
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::set('xx', [
    'k' => 'K',
    'm' => 'M',
    'b' => 'B',
    't' => 'T',
    'q' => 'Q',
]);

echo Number::short(1500); // output: "1.5K"
```
:::

Passing an empty array clears the overwrites for that language, restoring its default suffixes.

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::set('en', overwrites: ['k' => 'thousand']);
echo Number::short(1000); // output: "1thousand"

Lang::set('en', overwrites: []);
echo Number::short(1000); // output: "1k"
```

All the language sets live in the [`/sets`](https://github.com/short-number/short-number/tree/master/sets) directory in the root of the project. There, you can find suffixes that you can override.

Here is another example of simple overwrite:

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::set('zh', ['万' => ' 万']);

echo Number::short(12_000); // output: "1.2 万"
```

## Reset to Defaults
Use `resetToDefaults()` method to reset the language and overwrites to their default values. For language it will be `en` (English) and for overwrites it will be an empty array.

```php
use Serhii\ShortNumber\Lang;

Lang::resetToDefaults();
```
