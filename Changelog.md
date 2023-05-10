# Changelog

## v2.0.0

This version comes with numerous changes in the way Ren'Py can be installed

### Features

* [#21](https://github.com/Ayowel/renpy-setup-action/pull/21) We now install the latest Ren'Py release by default (previous versions were locked on 8.0.3)
* [#21](https://github.com/Ayowel/renpy-setup-action/pull/21) Download from GitHub by default - improves install speed for recent Ren'Py versions by downloading from Ren'Py releases. Github-based versions support partial version numbers such as `8.` or `8.0.` for lower maintenance
* [#21](https://github.com/Ayowel/renpy-setup-action/pull/21) Install a custom Ren'Py version by setting parameters with your GitHub repository's or your website's information

### Changes:

* [#21](https://github.com/Ayowel/renpy-setup-action/pull/21) Implemented deprecations - the install step won't occur implicitely if a different action is programmed and no Ren'Py install is found

## v1.2.1

### Fixes

* [#19](https://github.com/Ayowel/renpy-setup-action/pull/19) Fix issue that made the translate action unusable

### Changes

* [#19](https://github.com/Ayowel/renpy-setup-action/pull/19) If no language is provided to the translate action, the required languages will automatically be detected and the action will fail if none could be found

## v1.2.0

### Features

* [#16](https://github.com/Ayowel/renpy-setup-action/pull/16) Add `exec` action for arbitrary Ren'Py command runs
* [#18](https://github.com/Ayowel/renpy-setup-action/pull/18) Add `nothing` action. This action is a noop for os-specific outputs usage.
* [#19](https://github.com/Ayowel/renpy-setup-action/pull/19) Add `translate` action

### Fixes

* [#17](https://github.com/Ayowel/renpy-setup-action/pull/17) Fix an issue that prevented the action's execution on MacOS runners

### Miscellaneous

* Updated README to use cache in all workflow examples and make it shorter and more readable

## v1.1.0

### Features

* [#10](https://github.com/Ayowel/renpy-setup-action/pull/10) Add android SDK install and build
* [#8](https://github.com/Ayowel/renpy-setup-action/pull/8) Add support for windows and macos runners

### Fixes

* [#9](https://github.com/Ayowel/renpy-setup-action/pull/9) Update `update/current.json` after a DLC install
* [#11](https://github.com/Ayowel/renpy-setup-action/pull/11) Use absolute paths instead of relative ones for action outputs even when a relative `install_dir` is provided.

### Deprecation

* [#7](https://github.com/Ayowel/renpy-setup-action/pull/7) Deprecate implicit installs. An error will be logged for jobs that use it until it is definitely removed.

### Miscellaneous

* [#5](https://github.com/Ayowel/renpy-setup-action/pull/5) and [#8](https://github.com/Ayowel/renpy-setup-action/pull/8) Testing improvements
* [#6](https://github.com/Ayowel/renpy-setup-action/pull/6), [#13](https://github.com/Ayowel/renpy-setup-action/pull/13), and [#14](https://github.com/Ayowel/renpy-setup-action/pull/14) Code architecture changes
* [#15](https://github.com/Ayowel/renpy-setup-action/pull/15) Add development branch for PRs and testing branch for integration tests during development

## v1.0.0

### Features

* Added distribute and lint actions

### Others

* Added numerous unit tests

## v0.1.0

Initial release

Easily load Ren'Py and DLCs for linting and building.
