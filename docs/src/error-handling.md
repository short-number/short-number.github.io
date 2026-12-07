---
outline: deep
title: Error Handling - 5.x
description: Learn about the exceptions thrown by Short Number and when they are thrown
---

# Error Handling
Learn which exceptions Short Number throws and when to expect them.

## Exceptions
| Exception | When it is thrown |
| --- | --- |
| `InvalidArgumentException` | Malformed language code, unknown suffix, empty formula, duplicate `inputDigits`, invalid `FormulaRule` digit counts, or negative `Config::decimals` |
| `LanguageNotFoundException` | `Number::short()`, `Lang::set()`, or an overwrite method receives an unregistered language, or `Lang::extend()` uses an unregistered base language |
| `LanguageAlreadyExistsException` | `Lang::register()` is called twice for the same language, or `Lang::extend()` targets an existing (built-in or registered) language |
| `BadMethodCallException` | `Lang::set()` is called with a second argument |
| `LogicException` | Configuration or language state is changed after `configureOnce()` |
| `MissingRuleException` | A language formula has no rule for the number's digit count |

These exceptions extend `Serhii\ShortNumber\Exceptions\ShortNumberException`, which extends `RuntimeException`:

- `LanguageNotFoundException`
- `LanguageAlreadyExistsException`
- `MissingRuleException`
