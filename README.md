# phpurs-bundle-example

This repository preserves a generated PHP bundle from an earlier PHPurs compiler
revision. `phpurs.php` is a demonstration artifact, not compiler or handwritten
library source. Its repeated runtime definitions reflect that historical output.

Run the bundled example with:

```sh
php phpurs.php
```

Expected output:

```text
Hello, World! 2 + 2 = 4
```

Check its PHP syntax with `php -l phpurs.php`. The repository contains neither
the original PureScript source nor a build configuration, so this artifact cannot
be regenerated from this checkout alone. Keep it unchanged when formatting or
refactoring maintained source packages.

For a new application, use `phpurs-starter`. Current PHPurs applications can
produce a bundle with:

```sh
spago fetch
phpurs --main Main --bundle-only
php output/Main/main.bundle.php
```

Composer dependencies remain external to generated bundles and are loaded
automatically when `vendor/autoload.php` is present.
