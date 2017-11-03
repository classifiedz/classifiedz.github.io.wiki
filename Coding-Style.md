## Coding style enforced is PHP PSR-1 taken from [PHP PSR-1](http://www.php-fig.org/psr/psr-1/)  

- **Files** MUST use only `<?php` and `<?= tags`.
- **Files** MUST use only `UTF-8` without BOM for PHP code.
- **Files** SHOULD either declare symbols (classes, functions, constants, etc.) or cause side-effects (e.g. generate -
 output, change .ini settings, etc.) but SHOULD NOT do both.
- **Class names** MUST be declared in `StudlyCaps`.
- **Class constants** MUST be declared in `all upper case with underscore separators`.
- **Method names** MUST be declared in `camelCase`.

Declarations and side effects:
```php
<?php
// side effect: change ini settings
ini_set('error_reporting', E_ALL);

// side effect: loads a file
include "file.php";

// side effect: generates output
echo "<html>\n";

// declaration
function foo()
{
    // function body
}
```

Declarations without side effects:
```php
<?php
// declaration
function foo()
{
    // function body
}

// conditional declaration is *not* a side effect
if (! function_exists('bar')) {
    function bar()
    {
        // function body
    }
}
```

Namespaces and Classes
```php
<?php
// PHP 5.3 and later:
namespace Vendor\Model;

class Foo:
{
}
```

Constants:
```php
<?php
namespace Vendor\Model;

class Foo
{
    const VERSION = '1.0';
    const DATE_APPROVED = '2012-06-01';
}
```
Methods:
``` php
camelCase()
```