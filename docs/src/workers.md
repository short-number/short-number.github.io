---
outline: deep
title: Long-running Workers - 5.x
description: Use Short Number safely in Octane, RoadRunner, Swoole, FrankenPHP and other long-running PHP workers
---

# Long-running Workers

PHP-FPM resets static state after every request. Long-running workers such as Laravel Octane, RoadRunner, Swoole and FrankenPHP (worker mode) don't, so a global change made in one request leaks into every later request handled by the same worker. For example, one call to `Lang::set('ru')` makes all later requests return Russian output.

Short Number 5 avoids this in two ways:

- **Per-call language:** [Number::short($number, $language)](/api-reference#number-short) picks the language without touching global state.
- **Boot-time lock:** [Number::configureOnce()](/api-reference#number-configureonce) applies your configuration and then locks it. After that, every method that changes global configuration or language state throws a [LogicException](/api-reference#exceptions) instead of silently leaking into other requests.

The lock is per worker process. Each worker runs your boot code once and is then locked independently.

## Recommended Setup

Do all global setup once at boot, then pass the language on each call. 2 first steps are optional if you don't need custom languages or overwrites.

1. Register custom languages with `Lang::register()` or `Lang::extend()`.
2. Set overwrites with `Lang::overwrite()` or `Lang::setOverwrites()`.
3. Lock the configuration with `Number::configureOnce()`.
4. Pass the language to `Number::short()` per call.

```php
use Serhii\ShortNumber\Config;
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

// Boot once
Lang::extend('de', from: 'en', suffixes: [
    'k' => ' Tsd.',
    'm' => ' Mio.',
]);

Number::configureOnce(new Config(decimals: 1));

// Per request
echo Number::short(1_500, 'de'); // output: "1.5 Tsd."
```

Use `Lang::register()` in the same boot step if you need a fully custom formula instead of reusing an existing language's formula.

### Laravel Octane

Put the boot code in a service provider:

```php
namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Serhii\ShortNumber\Config;
use Serhii\ShortNumber\Lang;
use Serhii\ShortNumber\Number;

final class ShortNumberServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        Lang::overwrite('ru', ['тыс' => ' тысяч']);
        Number::configureOnce(new Config(decimals: 1));
    }
}
```

Then pass the language where you format numbers:

```php
use Serhii\ShortNumber\Number;

$language = $request->user()?->language ?? 'en';

echo Number::short($value, $language); // e.g. "1.5 тысяч" for 'ru'
```

After `configureOnce()`, [these](/configurations/output#what-is-locked) methods throw `LogicException`. Don't call any of them per request. Use the language argument of `Number::short()` instead. Read [Lock the Configuration](/configurations/output#lock-the-configuration) for more details about `configureOnce()`.

## Overwrites

Overwrites are global state too, so set them at boot, before `configureOnce()`:

```php
Lang::overwrite('en', ['k' => 'kilo']);
Lang::overwrite('ru', ['тыс' => ' тысяч']);

Number::configureOnce(new Config(decimals: 1));

echo Number::short(1_500, 'ru'); // output: "1.5 тысяч"
```

You can't change overwrites after the lock. If you need different output for the same language (for example, `ru` with and without a space), register or extend a separate language at boot and choose between them per call.

## Single-language Applications

If your application serves one language, call `Lang::set()` at boot, before `configureOnce()`, and omit the language argument afterwards. If it serves several, leave the global language at its default and always pass the code to `Number::short()`.
