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
spago build --backend-args "--main Main --bundle-only --autoload-path vendor/autoload.php"
php output/Main/main.bundle.php
```

Run those build commands in an application with a configured PHPurs backend and
the TAST-enabled PureScript compiler. Composer dependencies remain external to
current bundles.
