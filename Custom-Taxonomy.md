    H::register_taxonomy( $post_type, $args )

## Parameters

`$post_type` (string) - Attached to which post type

`$args` (string/array) - Taxonomy name or Array of arguments:

- `name` (string) - Unique name for the taxonomy. Singular and lowercase.

- `label` (string) - Text shown in admin panel. Singular and Titleize.

- `slug` (string) - *Optional* - Base URL for taxonomy page, cannot be the same as existing post type. (Default: same as name)

- `supports` (array) - *Optional* - Additional feature, available args are:

    - `rest-api` - allow API call to this taxonomy

## EXAMPLE

Registering "BRAND" taxonomy to "PRODUCT" post type:

**SIMPLE**

```php
H::register_taxonomy('product', 'brand');
```

**ADVANCED** - Label and slug can be different from name

```php
H::register_taxonomy('product' , array(
  'name' => 'brand',
  'label' => 'Product Brand',
  'slug' => 'b'
) );
```

**Note**: After this, you need to visit "Settings > Permalink" in WP Admin to refresh the URL.

![Edje WordPress - Product Custom Post Type](http://cdn.setyono.net/edjewp/cpt-product.jpg)

-----

**ADVANCED** - Allow API Call to this taxonomy

```php
H::register_taxonomy('product' , array(
  'name' => 'brand',
  'label' => 'Product Brand',
  'slug' => 'b',
  'supports' => array('rest-api')
) );
```