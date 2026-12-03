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
composer update serhii/short-number:^5.0
```
