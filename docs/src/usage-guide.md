---
outline: deep
title: Usage Guide - 4.x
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
Use `Serhii\ShortNumber\Lang::set()` to change the language.

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru');

echo Number::short(1_893_234); // output: "1млн"
```

`Lang::set()` also accepts locale variants like `ru-RU` or `en_US` and normalizes them to the two-letter code. See [Locale Variants](/configurations/language#locale-variants) for details.

Every PHP `int` is supported, up to `PHP_INT_MAX` (`9,223,372,036,854,775,807`).

## Configure Output
Use `Serhii\ShortNumber\Config` to control decimal places and capitalization:

```php
use Serhii\ShortNumber\Config;
use Serhii\ShortNumber\Number;

Number::configure(new Config(decimals: 1, upperCase: true));

echo Number::short(12_345); // output: "12.3K"
```

See [Output Configurations](/configurations/output.html) for all available options.
