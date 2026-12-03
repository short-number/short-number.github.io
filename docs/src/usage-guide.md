---
outline: deep
title: Usage Guide - 4.x
description: Learn how to use Short Number library in your application
---

# Usage Guide
To convert a number to a short number, you can use the `Serhii\ShortNumber\Number` class with its `short` method.

```php
use Serhii\ShortNumber\Number;

echo Number::short(1_893_234); // output: "1m"
echo Number::short(20_234); // output: "20k"
```

To change the language used for the abbreviated number, use the `Serhii\ShortNumber\Lang` class and its `set()` method.

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru');

echo Number::short(1_893_234); // output: "1млн"
```

`Lang::set()` also accepts locale variants like `ru-RU` or `en_US` and normalizes them to the two-letter code. See [Locale Variants](/configurations/language#locale-variants) for details.

Every PHP `int` is supported, up to `PHP_INT_MAX` (`9,223,372,036,854,775,807`).

Learn how to configure the library on the [Output Configurations](/configurations/output.html) page.
