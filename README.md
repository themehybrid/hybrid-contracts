# Hybrid Contracts

A Standalone package that provides general usage interfaces for the Hybrid Core framework.

## Requirements

* PHP 8.3+.
* [Composer](https://getcomposer.org/) for managing PHP dependencies.

## Usage

### Render exceptions as HTML

`Hybrid\Contracts\Core\ExceptionRenderer` has one method, `render( $throwable )`. It takes a `Throwable` and returns an HTML string. Hybrid Core's `Hybrid\Core\Exceptions\Handler` uses a bound renderer to build the body of its WordPress error page.

```php
use Hybrid\Contracts\Core\ExceptionRenderer;

class SiteRenderer implements ExceptionRenderer {

    public function render( $throwable ) {
        return '<p>' . esc_html__( 'This page is down.', 'your-text-domain' ) . '</p>';
    }
}

$app->bind( ExceptionRenderer::class, SiteRenderer::class );
```

The handler passes the returned string to `wp_die()` without escaping it. Escape everything your renderer outputs. See the Hybrid Core README for how to turn the WordPress error page on.

## Copyright and License

This project is licensed under the [GNU GPL](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html), version 2 or later.

2008&thinsp;&ndash;&thinsp;2026 &copy; [Theme Hybrid](https://themehybrid.com).

## Third-Party Licenses

Hybrid Contracts utilizes code from the illuminate/* package(s).

Repositories:

<https://github.com/illuminate/*>

License: MIT License - <https://opensource.org/licenses/MIT>

Copyright (c) Taylor Otwell
