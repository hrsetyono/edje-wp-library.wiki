    H::register_post_type( $name, <$args> )

**PARAMETERS**

`$name` - *(string)*  
Must be singular and lower-case like: "product", "event".

`$args` - *(array) (optional)*  
The available arguments are:

- `icon` - *(string)*  
Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/).

- `taxonomy` - *(string)*  
Unique name for custom taxonomy. All lower case, separated with underscore.

- `columns` - *(array)*  
Order of columns shown in admin panel. Possible values are: title, author, date, thumbnail, content, any Custom Field, any Taxonomy (use the unique name), or a function that returns a string.

**EXAMPLE**

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'taxonomy' => 'brand',
  'columns' => array('thumbnail', 'title', 'price^', 'date')
) );
```

Having the Caret (`^`) symbol allow that column to be sortable.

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

- `label` - The text shown in Admin panel.

- `slug` - (Optional) The base URL for single taxonomy page; If not specified, it will use the **name** value. Following the snippet above, our URL will be like `mysite.com/ev/indoor` and `mysite.com/ev/outdoor`.

![Edje WordPress - Taxonomy with Category Label](http://cdn.setyono.net/edjewp/tx-category.jpg)

**COLUMNS**

You can customize the content of column by passing in a function.

```php
  ...
  'columns' => array(
    'thumbnail',
    'title',
    'price',
    'discount' => 'show_discounted_price'
  )
  ...

function show_discounted_price($post, $fields) {
  $discount = (int) $fields['discount'];
  $price = (int) $fields['price'];

  $total = $price - ($price * $discount / 100);
  $saving = $price - $total;

  return $discount . '% Discount - You save ' . $saving;
}
```

Column Function parameter:

- `$post` - *(object)*  
The Post data. You can call the post_title, post_content, etc.

- `$fields` (array)
All the custom fields in Array format.

![Edje WordPress - Complex Column](http://cdn.setyono.net/edjewp/cpt-column.jpg)