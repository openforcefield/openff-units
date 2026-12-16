# Release History

Releases follow versioning as described in
[PEP440](https://www.python.org/dev/peps/pep-0440/#final-releases), where

* `major` increments denote a change that may break API compatibility with previous `major` releases
* `minor` increments add features but do not break API compatibility
* `micro` increments represent bugfix releases or improvements in documentation

Please note that all releases prior to a version 1.0.0 are considered pre-releases and many API changes will come before a stable release.

## 0.5.0

* #207 Bump supported Pint versions to 0.25-0.26
* #210 Support Python 3.15
* #215 Add tooling for distribution on PyPI

## 0.4.0

### Behavior changes

* #148 Switches version handling from `versioningit` to `setuptools-scm`
* #174 Drops support for Python 3.11
* #178 Define Pydantic schema on `Quantity`

# Other improvements

* #137 Add some NMR-related units
* #138 Support PEP 639
* #143 Updates how some data files are packaged
* #149 Runs tests with Python 3.14
* #150 Runs tests with Pint 0.25

## 0.3.1

### Behavior changes

* #120 Removes caching of unit registries
* #114 Drops support for Python 3.10

### Behavior changes

* #117 Fixes annotations in a stub file

### Documentation improvements

* #112 Documents quirk when running tests in parallel with `pytest-xdist`

