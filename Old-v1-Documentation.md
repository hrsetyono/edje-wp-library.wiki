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