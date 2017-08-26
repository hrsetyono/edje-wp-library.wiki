    H::register_post_type( $name, <$args> )

## PARAMETERS

`$name` (string)  
Must be singular and lower-case like: "product", "event".

`$args` (array) (optional)  
Available arguments are:

- `icon` (string)  
Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/).

- `taxonomy` (string)  
Unique name for custom taxonomy. All lower case, separated with underscore.

- `columns` (array)  
Order of columns shown in admin panel. [Read here](Table-Columns) for details.

- `supports` (array)
Add various functionality to the Post Type. Available values are:  
    - **comments**  
    - **revisions**  
    - **page-attributes** - make CPT behaves like page    
    - **jetpack-sitemap** - list these CPT in sitemap  
    - **jetpack-api** - allow edit via wordpress.com  

## EXAMPLE

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'taxonomy' => 'brand',
  'columns' => array('thumbnail', 'title', 'price^', 'date'),
  'supports' => array('comments')
) );
```

![Edje WordPress - Product Custom Post Type](http://cdn.setyono.net/edjewp/cpt-product.jpg)


## ADVANCED TAXONOMY

There are times when we need the Taxonomy name to be different from it's slug.

For example you want your Event category slug to be short `yoursite.com/e/..`. Here's how you set it:

```php
H::register_post_type('event' , array(
  'icon' => 'dashicons-calendar',
  'taxonomy' => array(
    'name' => 'event_category'
    'label' => 'Category',
    'slug' => 'e'
  )
);
```

- `name` (string)  
The unique name for the taxonomy.

- `label` (string)  
The text shown in Admin panel, singular.

- `slug` (string) (optional)  
The base URL for taxonomy page, cannot be the same as CPT. *Default: same as name*.

NOTE: **After changing slug**, visit Settings > Permalink to refresh the htaccess.

![Edje WordPress - Taxonomy with Category Label](http://cdn.setyono.net/edjewp/tx-category.jpg)


