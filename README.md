# infinispan-stubs

[![Check](https://github.com/marciopaiva/infinispan-stubs/actions/workflows/check.yml/badge.svg)](https://github.com/marciopaiva/infinispan-stubs/actions/workflows/check.yml)
[![Packagist](https://img.shields.io/packagist/v/marciopaiva/infinispan-stubs.svg)](https://packagist.org/packages/marciopaiva/infinispan-stubs)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#license)

Stubs of the `infinispan` PHP extension, a client for
[Infinispan](https://infinispan.org) and Red Hat Data Grid over Hot Rod,
their binary protocol. IDEs and static analysers read them to know the
extension's classes and functions without loading it.

The extension's source, documentation and issue tracker live in
[marciopaiva/infinispan-hotrod-rs](https://github.com/marciopaiva/infinispan-hotrod-rs/tree/main/php-ext).
The extension itself is installed with PIE from
[marciopaiva/infinispan-php](https://github.com/marciopaiva/infinispan-php).
This repository holds a copy of `php-ext/infinispan.stub.php`, published
on each release of the extension under the same version: install the
stubs version that matches your extension.

## Install

```sh
composer require --dev marciopaiva/infinispan-stubs
```

The package registers no autoloader: the extension declares the real
classes at run time, and the stub is only read by tools.

* **PhpStorm, Intelephense:** they index `vendor/`, so nothing else is
  needed.
* **PHPStan:** with
  [phpstan/extension-installer](https://github.com/phpstan/extension-installer)
  the stub is picked up on its own. Without it, add the package's
  configuration to your `phpstan.neon`:

  ```neon
  includes:
      - vendor/marciopaiva/infinispan-stubs/extension.neon
  ```

* **Psalm:** list the stub in `psalm.xml`:

  ```xml
  <stubs>
      <file name="vendor/marciopaiva/infinispan-stubs/infinispan.stub.php"/>
  </stubs>
  ```

## How it stays current

The source repository's CI checks that the stub matches the extension
on every PHP version it supports, by reflection. On each release, the
Release workflow in `infinispan-php` copies the stub from the source tag
`php-ext-vX.Y.Z` here and tags it `X.Y.Z`. Do not edit the stub in this
repository: change it in the source repository.

## License

MIT or Apache-2.0, at your option.
