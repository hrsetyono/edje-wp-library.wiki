    H::register_taxonomy( $name, [$args] )

`$name` (string) - Unique name of the Taxonomy. Example: "brand", "city". Don't use these [reserved name](https://codex.wordpress.org/Reserved_Terms).

`$args` (array - optional) - Available arguments are:

- **post_type** (string) - Default is "post".

- **label** (string) - Custom diplay name in admin panel. Default is derived from `$name`.

- **slug** (string) - Base URL for taxonomy page, cannot be the same as existing post type. Default is the same as `$name`.

- **supports** (array) - Additional feature. Available values are:

    - `rest-api` - allow API call to this taxonomy

> **IMPORTANT**: Every time you add / change taxonomy, visit "Settings > Permalink" in WP Admin to clear the cache.

## Example

Registering "BRAND" taxonomy to "PRODUCT" post type:

```php
H::register_taxonomy( 'brand', [
  'post_type' => 'product'
] );
```

![Edje WordPress - Custom Taxonomy](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/register-tax.jpg)

If you want custom label and slug:

```php
H::register_taxonomy('brand' , array(
  'post_type' => 'product',
  'label' => 'The Brand',
  'slug' => 'b'
) );
```