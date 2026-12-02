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
echo Number::short(20_234); // output: "20m"
```

If you need to change the language of the short number, you can use the `Serhii\ShortNumber\Lang` with its `set` method.

```php
use Serhii\ShortNumber\Lang;

Lang::set('ru');

echo Number::short(1_893_234); // output: "1млн"
```

`Lang::set()` also accepts locale variants like `ru-RU` or `en_US` and normalizes them to the two-letter code. See the [Locale Variants ](/configurations/language#locale-variants) section for details.

Numbers larger than 999 quadrillions (`999,999,999,999,999,999`) throw [LargeNumberException](https://github.com/short-number/short-number/blob/master/src/Exceptions/LargeNumberException.php).

Learn how to configure the library on the [Configuration](/configurations/output.html) page
