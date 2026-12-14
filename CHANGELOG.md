# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Require Ruby 3.4 or newer (previously 3.0). ([#8](https://github.com/limited-effort/snfoil-context/pull/8))
- Require `activesupport` 8.1.4.1 or newer (previously 5.2.6), the first release with no known security advisories.

## [1.3.1] - 2025-08-11

### Changed

- `authorize` can be defined more than once for the same action, including in a subclass that inherits one from its parent. The last definition replaces the earlier one instead of raising `SnFoil::Context::Error`.

## [1.3.0] - 2025-07-01

### Changed

- An action defined without a primary method (`with:`) or block no longer raises when it is called. Its primary step is treated as a success (`true`), so its setup, before, `after_<action>_success` and `after_<action>` hooks run.

## [1.2.2] - 2025-04-23

### Changed

- Require Ruby 3.0 or newer (previously 2.6). ([#6](https://github.com/limited-effort/snfoil-context/pull/6))

## [1.2.1] - 2023-03-24

### Added

- `skip_first_authorize: true` and `skip_last_authorize: true` options for actions. They skip the `authorize` call after the setup interval or after the before interval. Pass them to the action or set them in an earlier hook. ([#5](https://github.com/limited-effort/snfoil-context/pull/5))

### Removed

- **Breaking:** Actions no longer set the `:authorized` option added in 1.2.0. ([#5](https://github.com/limited-effort/snfoil-context/pull/5))

## [1.2.0] - 2022-12-14

### Added

- Actions set an `:authorized` option to track the `authorize` calls: `false` before setup, `:setup` after the first `authorize` call and `:before` after the second. Any `:authorized` value passed to the action is overwritten. ([#4](https://github.com/limited-effort/snfoil-context/pull/4))

## [1.1.0] - 2022-10-05

### Fixed

- `action` and `interval` no longer overwrite an instance method that already exists with an interval's name (for example `setup_expire` defined earlier in the class, in an included module or in a parent class). ([#2](https://github.com/limited-effort/snfoil-context/pull/2))

## [1.0.1] - 2022-08-08

### Changed

- Require Ruby 2.6 or newer (previously 2.7).

## [1.0.0] - 2022-05-11

First stable release. ([#1](https://github.com/limited-effort/snfoil-context/pull/1))

### Changed

- **Breaking:** Contexts are initialized with an `entity:` keyword (`new(entity: user)`) instead of a positional argument.
- **Breaking:** Hooks take a method name through `with:` (`before_expire with: :check_token`) instead of a positional argument.
- Require Ruby 2.7 or newer (previously 2.5).

## [0.0.4] - 2021-10-28

### Added

- `interval` and `intervals` class methods to define custom intervals. Each one gets a class method to register hooks and an instance method that returns the options it is given.
- `#run_interval(name, **options)`, which runs an interval's hooks and then its instance method.
- Subclasses inherit their parent's hooks and `authorize` configuration. Defining an action in a subclass that its parent already defines raises `SnFoil::Context::Error`.

### Changed

- **Breaking:** `#run_action_group` was replaced by `#run_interval`.
- **Breaking:** Hook blocks, primary action blocks and `if:`/`unless:` procs receive the options as keyword arguments (`**options`).
- **Breaking:** The class-level `i_authorizations` reader was renamed to `snfoil_authorizations`.
- An `:action` option passed to an action is kept instead of being replaced with the action's name.
- License changed from MIT to Apache-2.0.

### Fixed

- Actions with registered hooks no longer raise `ArgumentError` on Ruby 3.

### Known issues

- An instance method with an interval's name that exists before `action` or `interval` is called (for example defined earlier in the class or in an included module) is replaced by the default method that returns the options. Fixed in 1.1.0.

## [0.0.2] - 2021-10-14

### Changed

- `#run_action_group` is public.

### Fixed

- Running an action on a subclass of the class that defined it no longer raises `NoMethodError`.

### Known issues

- Subclasses do not run their parent's hooks or `authorize` configuration, so authorization is skipped for them. Fixed in 0.0.4.
- On Ruby 3, an action raises `ArgumentError` when a hook is registered for any of its intervals. Fixed in 0.0.4.

## [0.0.1] - 2021-10-12

Initial release.

### Added

- `SnFoil::Context`, a concern with an `action` class method. `action :name` takes a primary method (`with:`) or a block and defines the `setup_<action>`, `before_<action>`, `after_<action>_success`, `after_<action>_failure` and `after_<action>` hooks, each accepting a method name or a block with `if:` and `unless:` options.
- `authorize` class method to configure authorization for one action or as a default. It runs after the setup and before hooks of every action.
- `SnFoil::Context::Error` and `SnFoil::Context::ArgumentError`.
- Require Ruby 2.5 or newer and `activesupport` 5.2.6 or newer.

### Known issues

- Running an action on a subclass of the class that defined it raises `NoMethodError`. Fixed in 0.0.2.
- On Ruby 3, an action raises `ArgumentError` when a hook is registered for any of its intervals. Fixed in 0.0.4.
