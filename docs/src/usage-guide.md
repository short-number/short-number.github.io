---
outline: deep
title: Usage Guide - 5.x
description: Learn how to use Short Number library in your application
---

# Usage Guide
Use `Serhii\ShortNumber\Number::short()` to format an integer as a compact number.

```php
use Serhii\ShortNumber\Number;

echo Number::short(1_893_234); // output: "1m"
echo Number::short(20_234); // output: "20k"
```

Negative numbers are supported:

```php
echo Number::short(-1_893_234); // output: "-1m"
```

## Change the Language
Use `Serhii\ShortNumber\Lang::set()` to select a registered language.

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Lang::set('ru');

echo Number::short(1_893_234); // output: "1млн"
```

`Lang::set()` also accepts locale variants like `ru-RU` or `en_US` and normalizes them to the two-letter code. See [Locale Variants](/configuration/languages#locale-variants) for details.

To use a different language for a single call without changing the active language, pass the code as the second argument:

```php
use Serhii\ShortNumber\Number;

echo Number::short(1_893_234, 'ru'); // output: "1млн"
```

Custom languages are added with `Lang::register()` or `Lang::extend()`. See [Register a Language](/configuration/custom-languages#register-a-language) and [Extend a Language](/configuration/custom-languages#extend-a-language) for details.

Every PHP `int` is supported, up to `PHP_INT_MAX` (`9,223,372,036,854,775,807`).

## Configure Output
Use `Serhii\ShortNumber\Config` to control decimal places and capitalization:

```php
use Serhii\ShortNumber\Config;
use Serhii\ShortNumber\Number;

Number::configure(new Config(decimals: 1, upperCase: true));

echo Number::short(12_345); // output: "12.3K"
```

See [Formatting](/configuration/formatting) for all available options. Note that `configureOnce()` also locks language changes; use the second argument of `Number::short()` for per-call language selection.
