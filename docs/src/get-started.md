---
outline: deep
title: Get Started - 4.x
description: Learn how to install Short Number library and get started with it
---

# Get Started
Lightweight package shortens given number to a short representation of it. For example **1234** will be formatted to **1k** and **20244023** to **20m**. Package supports multiple languages, the default it's set to English.

:::tip Read More
For more details about this library you can find on the ["What is Short Number?"](/what-is-short-number) page.
:::

## Quick Start
To use Short Number, first, you need to install it via [Composer](https://getcomposer.org/) package manager and have minimum PHP version `8.1` and the [`mbstring`](https://www.php.net/manual/en/book.mbstring.php) extension enabled (used by the `upperCase` option).

```bash
composer require serhii/short-number:^4.0
```

## Supported PHP Versions
The list of all supported PHP versions:

- [8.1 (enums, readonly properties)](https://www.php.net/releases/8.1/en.php)
- [8.2 (readonly classes, intersection types)](https://www.php.net/releases/8.2/en.php)
- [8.3 (typed class const, override)](https://www.php.net/releases/8.3/en.php)
- [8.4 (property hooks, asymmetric visibility)](https://www.php.net/releases/8.4/en.php)
- [8.5 (URI extension, pipe operator, clone with)](https://www.php.net/releases/8.5/en.php)
- [8.6 (partial function application, clamp function)](https://www.php.net/releases/8.6/en.php)
