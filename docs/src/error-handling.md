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
| `InvalidArgumentException` | Malformed language code, unknown suffix, empty formula, duplicate `inputDigits`, or negative `Config::decimals` |
| `LanguageNotFoundException` | `Lang::set()` or an overwrite method receives an unregistered language, or `Lang::extend()` uses an unregistered base language |
| `LanguageAlreadyExistsException` | `Lang::register()` or `Lang::extend()` is called twice for the same language |
| `BadMethodCallException` | `Lang::set()` is called with a second argument |
| `LogicException` | A language method is called after `configureOnce()` |
| `MissingRuleException` | A language formula has no rule for the number's digit count |

These exceptions extend `Serhii\ShortNumber\Exceptions\ShortNumberException`, which extends `RuntimeException`:

- `LanguageNotFoundException`
- `LanguageAlreadyExistsException`
- `MissingRuleException`
