# Changelog

All notable changes to `laravel-mass-update` will be documented in this file.

## v2.1.0 - 2026-12-08

### What's Changed

* `massUpdate()` now accepts backed enums in array records, both as update values and as `uniqueBy` values, by @hanming5 in https://github.com/iksaku/laravel-mass-update/pull/21

If a backed enum also implements Laravel's `Arrayable` or `Jsonable` interface, passing the enum directly now stores its backing value. To keep storing its JSON representation, pass the result of `toArray()` or `toJson()` as the update value.

### New Contributors

* @hanming5 made their first contribution in https://github.com/iksaku/laravel-mass-update/pull/21

**Full Changelog**: https://github.com/iksaku/laravel-mass-update/compare/2.0.0...2.1.0

## v2.0.0 - 2026-04-13

### What's Changed

* Laravel 13.x Compatibility by @laravel-shift in https://github.com/iksaku/laravel-mass-update/pull/19

### Breaking Changes

* The `Mode::massUpdateQuietly()` method has been removed in favor of Laravel's built-in `Model::withoutTimestamps()` method. [Learn more](https://laravel.com/docs/11.x/eloquent#timestamps)

**Full Changelog**: https://github.com/iksaku/laravel-mass-update/compare/1.0.9...2.0.0

## 1.0.5 - 2023-02-02

- [d4c4013](https://github.com/iksaku/laravel-mass-update/commit/d4c4013dcb64b4129e86739a66f87b9e860a7e10) Fix shields
- [2a4fe97](https://github.com/iksaku/laravel-mass-update/commit/2a4fe975ecaa72a2c070da9a76860f61c7cb2001) Adds ability to prevent updated_at timestamp ([#6](https://github.com/iksaku/laravel-mass-update/pull/6))
- [88d2c88](https://github.com/iksaku/laravel-mass-update/commit/88d2c88ac6400a43bbf9deabb31e260c20ab9955) Laravel 10.x Compatibility ([#7](https://github.com/iksaku/laravel-mass-update/pull/7))

## 1.0.4 - 2022-01-21

- [bbfb4ac](https://github.com/iksaku/laravel-mass-update/commit/bbfb4ac773b7131dd2f541f1a9fefc9a78ad357d) Added support for upcoming Laravel 9 release :tada:

## 1.0.3 - 2021-08-05

- [19f01cd](https://github.com/iksaku/laravel-mass-update/commit/19f01cd2a3ec441d741189aedeaa6e5834b65408) Ability to define mass-update unique keys inside Model.

## 1.0.2 - 2021-08-05

- [26946f6](https://github.com/iksaku/laravel-mass-update/commit/26946f66b3930af097052f85a06933f7b301f3e9) Fix value quoting with complex-quoted strings and float values.
- [d208e03](https://github.com/iksaku/laravel-mass-update/commit/d208e031f1412ad805f680667fbc18cbef85563b) Ability to compile more value types for mass-update query.

## 1.0.1 - 2021-06-28

- [3acbe63](https://github.com/iksaku/laravel-mass-update/commit/3acbe634b5abee298102f3e3a56d2a133f7cfffb) Skip query execution if no updates are detected in the given Eloquent models.

## 1.0.0 - 2021-06-28

- Initial Release
