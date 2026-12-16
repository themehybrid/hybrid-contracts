# Change Log

You can see the changes made via the [commit log](https://github.com/themehybrid/hybrid-contracts/commits/master) for the latest release.

## [3.0.0-alpha.1] - 2026-12-16

### Breaking

- **Requires PHP 8.3.**
  - **You'll notice:** Composer refuses to install on PHP 8.2.
  - **Fix:** run PHP 8.3 or newer, or stay on 2.x.
  - **Why:** Laravel 13, which this release tracks, needs PHP 8.3.

- **Only the contracts Hybrid Core needs to boot stay here. The others move to
  the package that owns them, with no alias left behind.**
  - **You'll notice:** `Interface "Hybrid\Contracts\View\Factory" not found`, or
    the same for another name below.
  - **Fix:** change the import to the new name, and install the package that
    owns it:
    - `Encryption\DecryptException`, `EncryptException`, `Encrypter` and
      `StringEncrypter`: `Hybrid\Encryption\Contracts` (hybrid-encryption)
    - `Hashing\Hasher`: `Hybrid\Hashing\Contracts` (hybrid-hashing)
    - `Pipeline\Hub` and `Pipeline`: `Hybrid\Pipeline\Contracts`
      (hybrid-pipeline)
    - `View\Engine`, `Factory`, `View` and `ViewCompilationException`:
      `Hybrid\View\Contracts` (hybrid-view)
    - `Log\ContextLogProcessor`: `Hybrid\Log\Contracts` (hybrid-log)
    - `Events\ShouldDispatchAfterCommit` and `ShouldHandleEventsAfterCommit`:
      `Hybrid\Events\Contracts` (hybrid-events)
    - `Filesystem\Cloud`, `FileNotFoundException` and `LockTimeoutException`:
      `Hybrid\Filesystem\Contracts` (hybrid-filesystem)
  - **Removed:** `MaintenanceMode`. Hybrid Core 8.0 has no maintenance mode.
  - **Why:** installing Hybrid Core should not pull in interfaces for packages
    a site does not use. A package's own contracts now ship with it.

### Changed

- sync with https://github.com/illuminate/contracts/releases/tag/v13.45.0
- sync with https://github.com/laravel/framework/releases/tag/v13.45.0
  - `Config\Repository::all()` documents its return as `array<string, mixed>`.
  - `Debug\ExceptionHandler` documents the optional `isReporting()`,
    `buildContextForException()` and `shouldStopRetries()` methods.

### Added

- `Hybrid\Contracts\Core\ExceptionRenderer`: one method, `render( $throwable )`,
  that returns an exception as an HTML string. Hybrid Core 8.0 uses a bound
  renderer for its WordPress error page. The page prints the string as is, so
  the renderer must escape it.
- `Hybrid\Contracts\Broadcasting\HasBroadcastChannel`. Eloquent models implement it, so hybrid-database loads without hybrid-broadcasting installed.

## [2.0.4] - 2026-10-23

### Fixed

- Parse on PHP 8.2: `Filesystem` declared `VISIBILITY_PUBLIC` and
  `VISIBILITY_PRIVATE` as typed class constants, which need PHP 8.3, so
  loading the interface on 8.2 failed with a parse error.

## [2.0.3] - 2026-06-03

### Changed

- sync with https://github.com/illuminate/support/releases/tag/v12.58.0
- sync with https://github.com/illuminate/framework/releases/tag/v12.58.0
- lint php files
- Requires PHP 8.2 as minimum version

## [2.0.2] - 2024-08-01

### Changed

- sync with https://github.com/illuminate/contracts/releases/tag/v11.18.1
- Add composer sort-packages configuration
- Update copyright date
- Update lint php

## [2.0.1] - 2023-11-06

### Changed

- sync with https://github.com/illuminate/contracts/releases/tag/v10.25.1

## [2.0.0] - 2023-08-23

## [2.0.0-alpha.1] - 2023-02-04

### Added

- Added contracts
	- Arrayable
	- CanBeEscapedWhenCastToString
	- Config\Repository
	- Events\Dispatcher
	- Filesystem\Factory
	- Filesystem\FileNotFoundException
	- Filesystem\Filesystem
	- Filesystem\LockTimeoutException
	- Htmlable
	- Jsonable
	- View\Engine
	- View\Factory
	- View\View

## [1.0.2] - 2023-08-03

### Changed

- replace references to urls from http to https
- cleanup of CONTRIBUTING.md, README.md and PHP files dockblocks

## [1.0.1] - 2023-08-02

### Changed

- Update copyright year
- Update copyright author
- Bump php version from 5.6 -> 7.4
- Update attributes link
- Update license link
- Lint php files
- Lint composer.json

## [1.0.0] - 2021-08-01

### Added

- Launch.  Everything's new!
