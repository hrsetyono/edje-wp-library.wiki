Showing important bits of information at Admin Table is great for User Experience. Thus, you should edit them to fit your needs.

    H::register_columns( $post_type, $list )

**PARAMETERS**

`$post_type` (string)  
The Post Type's slug. You can change the columns in `post` or `page`.

`$list` (array)
List of columns. See example for details.

**EXAMPLE**

Normally, you set this when registering new Post Type like seen below:

```php
H::register_post_type('product' , array(
  'icon' => 'dashicons-cart',
  'columns' => array('thumbnail', 'title', 'price^', 'date')
) );
```

But you can also call this function separately:

```php
H::register_columns(`product`, array(
  'thumbnail', 'title', 'price^', 'date'
) );
```

The columns list accepts keywords, custom field, and custom taxonomy.

- The **keywords** are: `title`, `author`, `date`, `thumbnail`, `content`, and `comments`.
- The **caret** (^) symbol at the end of 'price^` makes the column sortable asc/descendingly. By default, Title and Comments are sortable.

### Advanced Use

**COMPLEX CONTENT**

```php
H::register_columns('product', array(
  ...
  'discount' => array(
    'content' => 'show_discounted_price'
  )
) );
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

- `$post` (object)  
The Post data. You can call the post_title, post_content, etc.

- `$fields` (array)  
All the custom fields in Array format.

![Edje WordPress - Complex Column](http://cdn.setyono.net/edjewp/cpt-column.jpg)

**USING ICON IN HEADER**

```php
  ...
  'price' => array(
    'icon' => 'dashicons-tag',
  ),
  'discount' => array(
    'icon' => 'dashicons-cart',
    'content' => 'show_discounted_price' // a function
  )
```

Icon names are [listed here](https://developer.wordpress.org/resource/dashicons/).

![Edje WordPress - Icon on Column](http://cdn.setyono.net/edjewp/cpt-column-icon.jpg)