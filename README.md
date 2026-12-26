<div align="center">

<img src="https://raw.githubusercontent.com/marciopaiva/infinispan-hotrod-rs/main/docs/assets/logo.svg" width="96" alt="">

# infinispan-stubs

**Autocomplete and static analysis for the [Infinispan extension for PHP](https://github.com/marciopaiva/infinispan-php).**

[![Check](https://img.shields.io/github/actions/workflow/status/marciopaiva/infinispan-stubs/check.yml?branch=main&style=flat-square&label=Check)](https://github.com/marciopaiva/infinispan-stubs/actions/workflows/check.yml)
[![Packagist](https://img.shields.io/packagist/v/marciopaiva/infinispan-stubs?style=flat-square&label=packagist&color=6366f1)](https://packagist.org/packages/marciopaiva/infinispan-stubs)

[Install](#install) · [Set up your tool](#set-up-your-tool) · [Guide](https://marciopaiva.github.io/infinispan-php/)

</div>

Your IDE, PHPStan or Psalm learns the extension's classes and functions without loading it. The package has no effect at run time.

## Install

```shell
composer require --dev marciopaiva/infinispan-stubs
```

Each version matches the extension's version of the same number. To get the one for your extension:

```shell
composer require --dev "marciopaiva/infinispan-stubs:$(php -r 'echo phpversion("infinispan");')"
```

## Set up your tool

| Tool | What to do |
|---|---|
| PhpStorm | Nothing: it reads `vendor/` |
| VS Code with [Intelephense](https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client) | Nothing: it reads `vendor/` |
| PHPStan with [extension-installer](https://github.com/phpstan/extension-installer) | Nothing |
| PHPStan without it | Include the file below |
| Psalm | List the stub, as below |

**PHPStan**, in `phpstan.neon`

```neon
includes:
    - vendor/marciopaiva/infinispan-stubs/extension.neon
```

**Psalm**, in `psalm.xml`

```xml
<stubs>
    <file name="vendor/marciopaiva/infinispan-stubs/infinispan.stub.php"/>
</stubs>
```

## Contributing

Do not edit the stub here: each release of the extension overwrites it. Change [`php-ext/infinispan.stub.php`](https://github.com/marciopaiva/infinispan-hotrod-rs/blob/main/php-ext/infinispan.stub.php) in the source repository, where CI compares it with the extension.

## Help

Ask questions in the [Discussions](https://github.com/marciopaiva/infinispan-hotrod-rs/discussions), shared by every Infinispan package here, and report bugs as [issues](https://github.com/marciopaiva/infinispan-hotrod-rs/issues).

## License

[MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
