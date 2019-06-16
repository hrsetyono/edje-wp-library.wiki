    H::override_columns( $post_type, $list );

Override columns in the Post / CPT listing table.

    H::add_column( $post_type, $arg );

Add a column in the Post / CPT listing table.

## Parameters

**OVERRIDE COLUMNS**

`$post_type` (string) - Post type's slug.

`$list` (array) - List of column names, it can contain:

- Native WP keywords: `title`, `author`, `date`, `thumbnail`, `content`, and `comments`.
- Taxonomy slug or ACF Custom Fields.
- Key-value pair. Key is the column name and Value is a callback that returns the output.

**ADD COLUMN**

`$post_type` (string)

`$arg` (string / array) - A column name or configuration for the column. The parameters are:

- `name` (string)
- `content` (function) - Callback that returns the output.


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
H::override_columns( 'product', array(
  'thumbnail', 'title', 'price^', 'date'
) );
```

If you only want to append a column:

```php
H::add_column( 'product', 'price^' );
```

## Special Symbols

Notice the caret (^) symbol at the example above? We provide many configurations done by using symbols. They are:

1. **Sortable** - Add caret (^) at the end of the column name. Example: `price^`.
1. **Icon Header** - Replace column name with Icon [available here](https://developer.wordpress.org/resource/dashicons/#laptop). Example: `price #dashicons-tag`.
1. **Positioning** - Place the new column at the right-side of this column. Only available for `H::add_column()`. Example: `price >title`.

![Edje WordPress - Icon on Column](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/column-icon.jpg)

## Advanced Examples

Let's say we have "discount" custom field stored as percentage. We want to show the final price and how much you save:

![Edje WordPress - Complex Column](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/column.jpg)

```php
H::override_columns( 'product', array(
  'thumbnail',
  'title',
  'Discount' => 'show_discounted_price',
  'date',
) );

function show_discounted_price( $post, $fields ) { 
  $discount = isset( $fields['discount'] ) ? $fields['discount'][0] : null;
  $price = isset( $fields['price'] ) ? $fields['price'][0] : null;

  $total = $price - ($price * $discount / 100);
  $saving = $price - $total;

  return $discount . '% Discount - You save ' . $saving;
}
```

If you only want to append a column:

```php
H::add_column( 'product', array(
  'name' => 'Discount',
  'content' => 'show_discounted_price',
) );
```

**PARAMETERS for Callback**

`$post` (WP_Post) - The Post data. 

`$fields` (array) - All custom fields gained from `get_post_custom()`. Weirdly, the values are inside array, so you need to call the first index with `[0]` just like example above.