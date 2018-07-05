    H::register_columns( $post_type, $list )

Showing important bits of information at Admin Table is great for User Experience.

## Parameters

`$post_type` (string) - The Post Type's slug. You can also change existing columns in `post` and `page`.

`$list` (array) - It accepts keywords, custom field, custom taxonomy, and even function.

- The **keywords** are: `title`, `author`, `date`, `thumbnail`, `content`, and `comments`.
- You can append **caret** (^) symbol to make the column sortable. Title, Comments, and Date are sortable by default.
- See advanced example below on how to use the Function.

## Examples

Normally, you set this when registering new Post Type like seen below:

```php
H::register_post_type( 'product' , array(
  'icon' => 'dashicons-cart',
  'columns' => array( 'thumbnail', 'title', 'price^', 'date' )
) );
```

But you can also do it separately:

```php
H::register_columns( 'product', array(
  'thumbnail', 'title', 'price^', 'date'
) );
```

## Advanced Examples

Let's say we have "discount" field stored as percentage. We want to show the final price and the saving:

```php
H::register_columns( 'product', array(
  ...
  'discount' => 'show_discounted_price'
) );

function show_discounted_price( $post, $fields ) { 
  $discount = (int) $fields['discount'];
  $price = (int) $fields['price'];

  $total = $price - ($price * $discount / 100);
  $saving = $price - $total;

  return $discount . '% Discount - You save ' . $saving;
}
```

**PARAMETER for Column Function**

`$post` (WP_Post) - The Post data. 

`$fields` (array) - All the custom fields in Key-value format.

![Edje WordPress - Complex Column](http://cdn.setyono.net/edjewp/cpt-column.jpg)

## Using Icons as Title

*(since 0.9.0)*

```php
H::register_columns( 'product', array(
  ...
  'price #dashicons-tag',
  'discount #dashicons-cart' => 'show_discounted_price'
) );
```

Icon names are [listed here](https://developer.wordpress.org/resource/dashicons/).

![Edje WordPress - Icon on Column](http://cdn.setyono.net/edjewp/cpt-column-icon.jpg)