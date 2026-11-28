---
outline: deep
title: Contribute Locale - 4.x
description: Learn how to contribute to Short Number library by adding a new locale
---

# Contribute Locale
One of the main features of Short Number is the ability to support multiple languages. If you want to add a new language to the library, you can do it by following the steps below.

:::warning Only Hindu-Arabic Numerals (0-9) Supported
For now, languages with their own numerical system like Arabic, Roman, etc. are not supported. But, I will definitely consider adding support for the ability to overwrite the numerical system in the future versions if I see a demand for it.
:::

## Step 1. Abbreviation Set
Add the language set to [`/sets/`](https://github.com/short-number/short-number/tree/master/sets) directory based on the language code. Here is the `/sets/en.php` set for English as an example:

```php
use Serhii\ShortNumber\AbbreviationSet;
use Serhii\ShortNumber\FormulaRule;

return new AbbreviationSet(formula: [
    new FormulaRule(inputDigits: 4, integerDigits: 1, suffix: 'k'),
    new FormulaRule(inputDigits: 5, integerDigits: 2, suffix: 'k'),
    new FormulaRule(inputDigits: 6, integerDigits: 3, suffix: 'k'),
    new FormulaRule(inputDigits: 7, integerDigits: 1, suffix: 'm'),
    new FormulaRule(inputDigits: 8, integerDigits: 2, suffix: 'm'),
    new FormulaRule(inputDigits: 9, integerDigits: 3, suffix: 'm'),
    new FormulaRule(inputDigits: 10, integerDigits: 1, suffix: 'b'),
    new FormulaRule(inputDigits: 11, integerDigits: 2, suffix: 'b'),
    new FormulaRule(inputDigits: 12, integerDigits: 3, suffix: 'b'),
    new FormulaRule(inputDigits: 13, integerDigits: 1, suffix: 't'),
    new FormulaRule(inputDigits: 14, integerDigits: 2, suffix: 't'),
    new FormulaRule(inputDigits: 15, integerDigits: 3, suffix: 't'),
    new FormulaRule(inputDigits: 16, integerDigits: 1, suffix: 'q'),
    new FormulaRule(inputDigits: 17, integerDigits: 2, suffix: 'q'),
    new FormulaRule(inputDigits: 18, integerDigits: 3, suffix: 'q'),
]);
```

The instance of the `AbbreviationSet` class should be the main thing returned from this file.

You should define the `formula` for your language. The formula is a list of `FormulaRule` objects. Each rule describes how to format a number with a specific amount of digits:

- `inputDigits`: The amount of digits in the number.
- `integerDigits`: The amount of digits to take from the beginning of the number. Must be at least `1`.
- `suffix`: The suffix for the number. Like `k` for thousands in English.

Here is how the English set maps input lengths to output:

| `inputDigits` | `integerDigits` | `suffix` | Input | Output |
| --- | --- | --- | --- | --- |
| `4` | `1` | `k` | `1,000` | `1k` |
| `8` | `2` | `m` | `44,000,000` | `44m` |
| `12` | `3` | `b` | `999,000,000,000` | `999b` |

For example, `inputDigits: 8` matches any number with `8` digits. `integerDigits: 2` keeps the first `2` digits (`44`), and `suffix: 'm'` is appended, producing `44m`.

`FormulaRule` also accepts two optional arguments for languages that need more control over the fractional part:

1. `significantDigits`:
    - The amount of digits to retain when `Config::decimals` is not set.
    - Default: `null`.
2. `minimumFractionDigits`:
    - The minimum amount of fractional digits to display.
    - Default: `0`.

This method of defining suffixes is super flexible and can be used for any language. Let's take a look at the more advanced example with Chinese language next.

### Significant Digits
Some languages use their own counting systems and need a different amount of digits. The Chinese set uses `significantDigits` and `minimumFractionDigits` to match CLDR formatting:

```php
use Serhii\ShortNumber\AbbreviationSet;
use Serhii\ShortNumber\FormulaRule;

return new AbbreviationSet(formula: [
    new FormulaRule(
        inputDigits: 5,
        integerDigits: 1,
        suffix: '万',
        significantDigits: 2,
    ),
    // ...
    new FormulaRule(
        inputDigits: 13,
        integerDigits: 1,
        suffix: '万亿',
        significantDigits: 2,
        minimumFractionDigits: 1,
    ),
    // ...
]);
```

For `12345` the first matching rule is `inputDigits: 5`. It keeps `1` integer digit and `2` significant digits, so the output is `1.2万`. For numbers in the `万亿` range, `minimumFractionDigits: 1` ensures that `1,000,000,000,000` is displayed as `1.0万亿` instead of `1万亿`.

:::tip Decimals Priority
If you explicitly pass `decimals` to `Config`, it takes priority over `significantDigits`. See [Decimals vs Significant Digits](/configurations/output.html#decimals-vs-significant-digits) for more details.
:::

## Step 2. Tests
In the [`/tests/Sets/`](https://github.com/short-number/short-number/tree/master/tests/Sets) directory, create a test file for your language. The file should be named based on the language name. For example, for the Chinese language, the file is named `ChineseSetTest.php`.

You can just copy the content of one of the existing test files and rewrite it for your language. Make sure to test all the possible cases.

The typical data provider for a test look like one below. It's a truncated version of the Chinese test provider:

```php
public static function provideLanguageSet(): array
{
    return self::withNegativeNumbers([
        ['0', 0],
        ['999', 999],
        // ....
        ['99京', 99_9054_2399_4223_9191],
        ['99京', 99_9999_9999_9999_9999],
    ]);
}
```

One the left we tell how the output result should look like, and on the right, we provide the number that that we want to use as an input to our `Number::short()` method.

:::tip PHPUnit Data Providers
If you don't know about [PHPUnit Data Providers](https://docs.phpunit.de/en/10.5/writing-tests-for-phpunit.html#data-providers) you might want to read about it first before you provide the test data. It's a super easy way to provide test data for your tests.
:::

Keep in mind that you don't need to test negative numbers because they are going to be provided by the `self::withNegativeNumbers()` method that you use in your provider. Alternatively, you can change where to place `-` sign by providing a second argument to the `self::withNegativeNumbers()` method. For example, if you want to place `-` sign at the end of the number, you can do it like this:

```php
self::withNegativeNumbers([], '%s-');
```

But, you should obviously do it if your language requires it to be on the end of the number.

## Step 3. README File
Add new language to `README.md` file under the section **Languages** to let everybody know that this library supports your language.

```md{6}
## Languages
| Flag | Language           | Code |
| ---- | ------------------ | ---- |
| 🇷🇺   | Russian            | ru   |
| 🇬🇧   | English            | en   |
| 🇨🇳   | Chinese            | zh   |
```
