# CLAUDE.md — AI Assistant Guide for jenssegers/agent

## Project Overview

**jenssegers/agent** is a PHP library for parsing desktop and mobile user agents with Laravel integration. It extends the [`mobiledetect/mobiledetectlib`](https://github.com/serbanghita/Mobile-Detect) library, adding desktop device detection, browser detection, OS detection, robot detection, and version extraction.

## Repository Structure

```
/
├── src/
│   ├── Agent.php                 # Core class — extends Mobile_Detect
│   ├── AgentServiceProvider.php  # Laravel service provider
│   └── Facades/
│       └── Agent.php             # Laravel facade
├── tests/
│   ├── AgentTest.php             # Primary test suite (data-driven)
│   ├── BasicTest.php             # Extends Mobile Detect's BasicsTest
│   ├── UserAgentTest.php         # Extends Mobile Detect's UserAgentTest
│   └── VendorsTest.php           # Extends Mobile Detect's VendorsTest (excluded from default runs)
├── composer.json
├── phpunit.xml
├── .travis.yml
└── README.md
```

## Class Architecture

```
Mobile_Detect  (vendor: mobiledetect/mobiledetectlib)
    └── Jenssegers\Agent\Agent          extends Mobile_Detect
            └── AgentServiceProvider    registers Agent in Laravel IoC
                    └── Facades\Agent   static proxy for Laravel apps
```

`Agent` uses the **Decorator pattern** — it adds rules and methods on top of `Mobile_Detect` without altering it.

## Key Source File: `src/Agent.php`

### Static Rule Arrays
These are merged with the parent's rules at runtime:

| Property | Purpose |
|---|---|
| `$additionalDevices` | Desktop devices (e.g., Macintosh) |
| `$additionalOperatingSystems` | Extended OS detection (Windows, OS X, Ubuntu, Debian, ChromeOS, etc.) |
| `$additionalBrowsers` | Browser detection (Chrome, Firefox, Safari, Edge, Opera, Vivaldi, IE, etc.) |
| `$additionalProperties` | Version regex patterns for browsers and OSes |
| `$robots` | Bot/crawler detection (Google, Bing, Facebook, Twitter, Yandex, etc.) |

### Key Public Methods

| Method | Description |
|---|---|
| `browser($ua)` | Returns detected browser name |
| `platform($ua)` | Returns detected OS/platform name |
| `device($ua)` | Returns detected device name |
| `isDesktop()` | True if not mobile, not tablet, and not a robot |
| `isPhone()` | True if mobile and not tablet |
| `isRobot($ua)` | True if UA matches a known bot |
| `robot($ua)` | Returns bot name |
| `languages($acceptLanguage)` | Parses Accept-Language header; returns sorted array |
| `version($property, $type)` | Extracts version string for a browser or OS |

### Magic Methods
`__call()` intercepts `is*()` calls — e.g., `isAndroidOS()`, `isChrome()`, `isMacintosh()` — and resolves them against detection rules.

## Development Workflow

### Prerequisites
- PHP >= 5.3.0
- [Composer](https://getcomposer.org/)

### Setup
```bash
composer install
```

### Running Tests
```bash
# Run default test suite (excludes VendorsTest)
vendor/bin/phpunit

# Run with code coverage (requires Xdebug)
mkdir -p build/logs
vendor/bin/phpunit --coverage-clover build/logs/clover.xml
```

### Running a Specific Test
```bash
vendor/bin/phpunit --filter testBrowsers
```

### Sending Coverage to Coveralls (CI only)
```bash
php vendor/bin/coveralls -v
```

## Testing Conventions

Tests live in `tests/AgentTest.php`. The pattern is **data-driven**: arrays of user agent strings with their expected detection results are iterated in loops.

```php
// Example pattern used throughout AgentTest.php
foreach ($this->browsers as $ua => $expected) {
    $this->agent->setUserAgent($ua);
    $this->assertEquals($expected, $this->agent->browser());
}
```

### Test Data Arrays
- `$operatingSystems` — UA → expected platform name
- `$browsers` — UA → expected browser name
- `$robots` — UA → expected robot name
- `$mobileDevices` — UA → expected device name
- `$browserVersions` — UA → expected version string
- `$operatingSystemVersions` — UA → expected OS version string

### When Adding New Browser/OS/Robot Support
1. Add the detection regex to the appropriate static array in `src/Agent.php` (e.g., `$additionalBrowsers`, `$robots`)
2. Add version pattern to `$additionalProperties` if version extraction is needed
3. Add corresponding test cases in `tests/AgentTest.php` to the relevant data array
4. Run `vendor/bin/phpunit` to confirm tests pass

## Key Conventions

- **PSR-4 autoloading**: Namespace `Jenssegers\Agent\` maps to `src/`
- **No `.env` files**: This is a stateless parsing library; no credentials or config files needed
- **Composer-managed**: Do not commit `vendor/`, `composer.lock`, or `composer.phar`
- **PHPUnit config**: `phpunit.xml` runs everything in `tests/` except `VendorsTest.php` (which requires a tmp file from the Mobile Detect vendor library)
- **Strict testing**: PHPUnit is configured with `stopOnFailure`, `strictCoverage`, and `convertErrorsToExceptions` — all tests must pass cleanly

## CI/CD

Travis CI (`.travis.yml`) runs tests against **PHP 5.3, 5.4, 5.5, 5.6, 7.0, and HHVM**. On success (excluding HHVM), coverage is sent to Coveralls.

## Laravel Integration

To use within a Laravel app:

1. Add to `config/app.php` providers: `Jenssegers\Agent\AgentServiceProvider::class`
2. Add facade alias: `'Agent' => Jenssegers\Agent\Facades\Agent::class`
3. Use via facade: `Agent::browser()`, `Agent::platform()`, `Agent::isDesktop()`

The `AgentServiceProvider` automatically injects the current request's HTTP headers (`$_SERVER`) into the Agent instance.

## Dependencies

| Package | Version | Role |
|---|---|---|
| `mobiledetect/mobiledetectlib` | ^2.7.6 | Base mobile detection engine |
| `illuminate/support` | ^4.0\|^5.0 | Laravel support (optional for non-Laravel use) |
| `phpunit/phpunit` | ^4.8\|^5.0 | Test runner (dev) |
| `satooshi/php-coveralls` | ^1.0 | Coverage reporting (dev) |

## Common Pitfalls

- `VendorsTest.php` requires a temporary file (`VendorsTest_tmp.php`) generated by the Mobile Detect vendor library. Do not run it directly unless that file exists.
- The `mergeRules()` method handles array merging carefully — avoid passing non-array values to rules.
- When overriding or extending `Agent`, call `getDetectionRulesExtended()` to get the full merged rule set.
- `version()` checks `$additionalProperties` first before delegating to the parent — keep version patterns in `$additionalProperties`, not parent arrays.
