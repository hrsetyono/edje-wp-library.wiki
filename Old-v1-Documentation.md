**TABLE OF CONTENTS**

1. [Custom Post Type](#custom-post-type)
1. [Custom Taxonomy](#custom-taxonomy)

# Custom Post Type

    H::register_post_type( $name, [$args] )

`$name` (string) - Unique name of the post type. Singular and lowercase like: "product", "event".

`$args` (array) - *Optional* - Available arguments are:

- `icon` (string) - Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/).

- `slug` (string) - The URL base of this CPT.

- `columns` (array) - Order of columns shown in admin panel. [Read more](Table-Columns).

- `supports` (array) - Add various functionality to the Post Type. Available values are:

    - **comments**
    - **revisions**  
    - **page-attributes** - make CPT behaves like page (parent/child, can use template)
    - **rest-api** - allow API call to this post type, enable editing via Jetpack too
    - **jetpack-sitemap** - list these CPT in Jetpack's sitemap  
    - **hidden** - No single page view


## Example

Create "PRODUCT" post type

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'columns' => array('thumbnail', 'title', 'price^', 'date'),
  'supports' => array('comments', 'revisions')
) );
```

![Edje WordPress - Product Custom Post Type](http://cdn.setyono.net/edjewp/cpt-product.jpg)

**Note**: In the picture above, we also added "Brand" custom taxonomy. [Read more](Custom-Taxonomy)

----

# Custom Taxonomy

    H::register_taxonomy( $post_type, $args )

## Parameters

`$post_type` (string) - Attached to which post type

`$args` (string/array) - Taxonomy name or Array of arguments:

- `name` (string) - Unique name for the taxonomy. Singular and lowercase.

- `label` (string) - Text shown in admin panel. Singular and Titleize.

- `slug` (string) - *Optional* - Base URL for taxonomy page, cannot be the same as existing post type. (Default: same as name)

- `supports` (array) - *Optional* - Additional feature, available args are:

    - `rest-api` - allow API call to this taxonomy

## Example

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