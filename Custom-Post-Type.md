    H::register_post_type( $name, <$args> )

## Parameters

`$name` (string) - Unique name of the post type. Singular and lowercase like: "product", "event".

`$args` (array) (optional) - Available arguments are:

- `icon` (string) - Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/).

- `columns` (array) - Order of columns shown in admin panel. [Read here](Table-Columns) for details.

- `supports` (array) - Add various functionality to the Post Type. Available values are:  
    - **comments**  
    - **revisions**  
    - **page-attributes** - make CPT behaves like page (parent/child, can use template)
    - **rest-api** - allow API call to this post type, enable editing via Jetpack too
    - **jetpack-sitemap** - list these CPT in Jetpack's sitemap  
    - **hidden** - No single page view


## Example

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'columns' => array('thumbnail', 'title', 'price^', 'date'),
  'supports' => array('comments', 'revisions')
) );
```

**Note**: [Read here](Custom-Taxonomy) to know about adding Taxonomy. In example above, we added "Brand" to help categorize our product.

![Edje WordPress - Product Custom Post Type](http://cdn.setyono.net/edjewp/cpt-product.jpg)