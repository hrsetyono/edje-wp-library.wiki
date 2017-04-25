    H::register_post_type( $name, <$args> )

**PARAMETERS**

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
**comments**,  
**page_attributes** (make CPT behaves like page),  
**jetpack_sitemap** (list these CPT in sitemap),  
**jetpack_api** (allow edit via wordpress.com)


- `rest_api` (bool)  
Enable API call on this CPT. *Default: false*

- `dashboard` (bool)  
Add this CPT to Dashboard's At-a-Glance widget. *Default: true*

**EXAMPLE**

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'taxonomy' => 'brand',
  'columns' => array('thumbnail', 'title', 'price^', 'date')
) );
```

![Edje WordPress - Product Custom Post Type](http://cdn.setyono.net/edjewp/cpt-product.jpg)

### Advanced Use

**TAXONOMY**

The word "category" is already used by **Posts**. So we can't use it on our own Post Type. But there are many cases where we can't find more fitting word. Luckily, we got that covered:

```php
  ...
  'taxonomy' => array(
    'name' => 'event_category'
    'label' => 'Category',
    'slug' => 'ev'
  )
  ...
```

- `name` (string)  
The unique name for the taxonomy.

- `label` (string)  
The text shown in Admin panel.

- `slug` (string) (optional)  
The base URL for taxonomy page, cannot be the same as CPT. *Default: same as name*. Following the snippet above, our URL will be like "mysite.com/ev/indoor". After setting this, you need to visit Settings > Permalink page to refresh the URL structure.

![Edje WordPress - Taxonomy with Category Label](http://cdn.setyono.net/edjewp/tx-category.jpg)


