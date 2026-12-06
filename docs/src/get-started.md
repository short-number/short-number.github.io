---
outline: deep
title: Get Started - 5.x
description: Learn how to install Short Number library and get started with it
---

# Get Started
This lightweight package shortens numbers to a compact representation. For example, **1234** will be formatted as **1k**, and **20,244,023** as **20m**. The package supports multiple languages and uses English by default.

:::tip Read More
For more details, see ["What is Short Number?"](/what-is-short-number).
:::

## Requirements

- PHP `8.3` or later
- [mbstring](https://www.php.net/manual/en/book.mbstring.php) extension enabled

## Installation
Install the package with [Composer](https://getcomposer.org/):

```bash
composer require serhii/short-number:^5.0
```

## Quick Start

```php
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

echo Number::short(1_893_234); // output: "1m"

// Use another language for a single call
echo Number::short(1_893_234, 'ru'); // output: "1млн"
```

See the [Usage Guide](/usage-guide) for more examples, or [Language Configurations](/configurations/language) to add custom languages and overwrite suffixes.

## Supported PHP Versions
The list of all supported PHP versions:

- [8.3 (typed class const, override)](https://www.php.net/releases/8.3/en.php)
- [8.4 (property hooks, asymmetric visibility)](https://www.php.net/releases/8.4/en.php)
- [8.5 (URI extension, pipe operator, clone with)](https://www.php.net/releases/8.5/en.php)
- [8.6 (partial function application, clamp function)](https://www.php.net/releases/8.6/en.php)
