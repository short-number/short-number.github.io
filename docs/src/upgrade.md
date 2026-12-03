---
outline: deep
title: Upgrade Guide - 5.x
description: Learn how to upgrade Short Number library from 4.x to 5.x
---

# Upgrade Guide from Version 4.x to 5.x

**Short Number 5** replaces a couple of deprecated warnings with actual exceptions and drops support for PHP 8.2 and lower. If you are using PHP 8.2 or lower, you will need to upgrade your PHP version before upgrading Short Number.

## Step 1: Composer File
In your `composer.json` file, update the version of the `serhii/short-number` package to the version `^5.0`:

```json
{
    "require": {
        "serhii/short-number": "^4.0" // [!code --]
        "serhii/short-number": "^5.0" // [!code ++]
    }
}
```

## Step 2: Composer Update
Then run the following command to update the package:

```bash
composer update serhii/short-number:^4.0
```

## Step 3: Rename Method
The method `conv` on the `Serhii\ShortNumber\Number` class was renamed to `short`:


```php
use Serhii\ShortNumber\Number;

echo Number::conv(1000); // [!code --]
echo Number::short(1000); // [!code ++]
```

Its behavior remains the same, but the name was changed to better reflect its purpose.

## Step 4: Named Argument
If you are using a named argument for the second argument of `Lang::set()`, rename `custom_translations` to `overwrites`:

```php
use Serhii\ShortNumber\Lang;

Lang::set('en', overwrites: [ // [!code ++]
Lang::set('en', custom_translations: [ // [!code --]
    'thousand' => 'kilo',
    'million' => 'mega',
    'billion' => 'bill',
]);
```

## Step 5: Change Overwrites
If you use Short Number's [overwrites feature](/configurations/language.html#overwrite-translations) to replace default translations, change the way you define the overwrites. Here are the old and new approaches:

::: code-group
```php [Old Way]
use Serhii\ShortNumber\Lang;

Lang::set('en', custom_translations: [
    'thousand' => 'kilo',
    'million' => 'mil',
    'billion' => 'bil',
    'trillion' => 'tril',
]);
```
```php [New Way]
use Serhii\ShortNumber\Lang;

Lang::set('en', overwrites: [
    'k' => 'kilo',
    'm' => 'mil',
    'b' => 'bil',
    't' => 'tril',
]);
```
:::

You can also overwrite quadrillions with `q` key, but quadrillions weren't supported in the previous version.

## Step 6: Delete Class
If you have been using the `Serhii\ShortNumber\Rule` class directly in your code — which was neither documented nor recommended — you will need to get rid of it completely. It wasn't a part of the public API.

```php
$rule = new Rule('thousand', [Rule::THOUSAND, Rule::MILLION - 1]); // [!code --:2]
$output = $rule->formatNumber($number);
```
