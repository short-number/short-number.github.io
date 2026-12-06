---
outline: deep
title: Upgrade Guide - 5.x
description: Learn how to upgrade Short Number library from 4.x to 5.x
---

# Upgrade Guide from Version 4.x to 5.x

**Short Number 5** removes the deprecations from version `4.x`, changes how languages are selected and registered, and requires PHP `8.3` or newer with the `mbstring` extension. Most applications only need the first four steps.

:::tip Possible Steps
Some steps are marked with <Badge type="warning" text="possible" />, as they only apply if you use the specific feature mentioned.
:::

## Step 1: Composer File
In your `composer.json` file, update the version of the `serhii/short-number` package to `^5.0`:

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
composer update serhii/short-number:^5.0
```

## Step 3: Bump PHP Version
Short Number 5 drops support for PHP `8.2` and lower. Upgrade your PHP version before upgrading the package:

```bash
php -v
```

## Step 4: Add the `mbstring` Extension
Short Number 5 requires `ext-mbstring`. Check whether it is installed:

```bash
php -m | grep mbstring
```

If the command prints nothing, install and enable the `mbstring` extension for your PHP version.

## Step 5: Remove the Second Argument from `Lang::set()` <Badge type="warning" text="possible" />

`Lang::set()` now only selects a registered language. Passing overwrites as the second argument throws `BadMethodCallException`. Use `Lang::overwrite()` to merge overwrites for one language, or `Lang::setOverwrites()` to replace all overwrites at once.

::: code-group
```php [Old Way]
use Serhii\ShortNumber\Lang;

Lang::set('en', overwrites: [
    'k' => 'kilo',
    'm' => 'mil',
]);
```
```php [New Way]
use Serhii\ShortNumber\Lang;

Lang::overwrite('en', [
    'k' => 'kilo',
    'm' => 'mil',
]);
```
:::

## Step 6: Replace Custom Languages <Badge type="warning" text="possible" />

`Lang::set('xx', [...])` no longer creates a custom language.

If the language only needs different suffixes, use `Lang::extend()`. It copies the formula of an existing language, which is the closest replacement for the old `Lang::set()` behavior:

::: code-group
```php [Old Way]
use Serhii\ShortNumber\Lang;

Lang::set('de', overwrites: [
    'k' => ' Tsd.',
    'm' => ' Mio.',
]);
```
```php [New Way]
use Serhii\ShortNumber\Lang;

Lang::extend('de', from: 'en', suffixes: [
    'k' => ' Tsd.',
    'm' => ' Mio.',
]);
```
:::

For a fully custom formula, use `Lang::register()` and then select the language with `Lang::set()` or pass the code to `Number::short()`:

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

Neither `register()` nor `extend()` selects the language. Registering an existing code replaces its built-in formula, and registering the same code twice throws `LanguageAlreadyExistsException`. `Lang::resetToDefaults()` now also clears languages added with either method.

## Step 7: Update `Lang::setOverwrites()` Calls <Badge type="warning" text="possible" />

`Lang::setOverwrites()` now replaces every language's overwrites instead of merging them. Call it once with the complete map, or use `Lang::overwrite()` for incremental changes.

```php
use Serhii\ShortNumber\Lang;

Lang::setOverwrites([
    'en' => ['k' => 'kilo'],
    'ru' => ['тыс' => ' тысяч'],
]);
```

Both `setOverwrites()` and `overwrite()` now throw `LanguageNotFoundException` for unregistered languages and `InvalidArgumentException` for suffixes the language does not use.

## Step 8: Update Exception Handling <Badge type="warning" text="possible" />

Unregistered languages now throw `LanguageNotFoundException`, which extends `RuntimeException`, instead of `InvalidArgumentException`:

::: code-group
```php [Old Way]
use Serhii\ShortNumber\Number;

try {
    Number::short(1000, 'xx');
} catch (InvalidArgumentException) {
    // not reached in 5.x
}
```
```php [New Way]
use Serhii\ShortNumber\Exceptions\LanguageNotFoundException;
use Serhii\ShortNumber\Number;

try {
    Number::short(1000, 'xx');
} catch (LanguageNotFoundException) {
    // language is not registered
}
```
:::

Malformed language codes still throw `InvalidArgumentException`. Negative `Config::decimals` now throws `InvalidArgumentException` as well.

## Step 9: Review `configureOnce()` Locking <Badge type="warning" text="possible" />

`configureOnce()` now locks `Lang::set()`, `Lang::register()`, `Lang::extend()`, `Lang::overwrite()`, `Lang::setOverwrites()` and `Lang::resetToDefaults()` in addition to the configuration. Use the language argument of `Number::short()` for per-call language selection:

```php
use Serhii\ShortNumber\Config;
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

Number::configureOnce(new Config(decimals: 1));

echo Number::short(5_935_235); // output: "5.9m"
echo Number::short(5_935_235, 'ru'); // output: "5.9млн"

Lang::set('ru'); // throws LogicException
```

See [Long-running Workers](/workers) for the recommended Octane, RoadRunner, Swoole and FrankenPHP setup.

## Step 10: Remove `LargeNumberException` Imports <Badge type="warning" text="possible" />

`LargeNumberException` was deprecated in version `4.8.0` and is removed in `5.0.0`. Every PHP `int` is supported, up to `PHP_INT_MAX`, so exception handling for large numbers can be deleted.

## Step 11: Replace `Number::singleton()` <Badge type="warning" text="possible" />

`Number::singleton()` was removed. The class only exposes static methods, so remove any singleton setup and call `Number::short()` directly.
