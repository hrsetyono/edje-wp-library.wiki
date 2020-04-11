```
H::override_columns( $post_type, $columns );

H::add_column( $post_type, $column );
```

`override_columns` - Override all columns with your list.

`add_column` - Append one column to the current table.

## Parameters

**`$post_type`** (string) - Post type's slug.

**`$columns` / `$column`** (array) - Column arguments.

- **`slug`** (string) - The column's ID.

- **`name`** (string / optional) - The shown label.

    Default: capitalized version of the slug.

- **`content`** (function / optional) - Return the column's content. Parameters: `($post, $custom_fields)`.

    Default: If your `slug` is one of the [Reserved slugs](#reserved-column-slugs), it will automatically return that content. Otherwise, you have to add this argument.

- **`sortable`** (boolean / optional) - Enable sorting, can only be alphabetically or numerically.

    Default: false

- **`icon`** (string / optional) - Replace the label with icon. Use the icon name from [dashicons](https://developer.wordpress.org/resource/dashicons/).

    Default: empty

- **`position_before`** (string / optional) - *Only for H:add_columns()* - Where to append the column.

    Default: 'date' (before Published Date)

- **`position_after`** (string / optional) - *Only for H:add_columns()* - Where to prepend the column.

    Default: empty


## Reserved Column Slugs

Using one of the reserved slug means the content is automatically populated. They are:

1. Built-in Columns

    - `title` - Post's title with edit, quick edit, etc links
    - `author`
    - `thumbnail` - Featured image 75x75 size
    - `content`
    - `comments`
    - `date` - Published date

2. Taxonomy Slug like `category`.

    - List all terms in comma-separated string.

3. ACF Custom Field

## Examples

You added 2 ACF Fields called `start_date` and `end_date`. You want to show this in 1 column

```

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