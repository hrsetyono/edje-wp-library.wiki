![Wordpress Custom Type](http://cdn.setyono.net/edge/wp-post-type.jpg)

    H::register_post_type( $name, <$args> )

`$name` - Must be singular and lower-cased:

    H::register_post_type( "product" );
    H::register_post_type( "event" );

Optional arguments list:

`icon` - Icon names are listed here [https://developer.wordpress.org/resource/dashicons/](https://developer.wordpress.org/resource/dashicons/).

`taxonomy` - The custom taxonomy (category).

`columns` - Order of columns shown in admin panel. Possible values are: title, author, date, thumbnail, any custom field, and taxonomy.

Example:

    H::register_post_type( "product" , array(
      "icon" => "dashicons-cart",
      "taxonomy" => "brand",
      "columns" => array("thumbnail", "title", "price^", "date")
    ) );

Having the Caret (`^`) symbol allow that column to be sortable.

### Advanced Use

**TAXONOMY**

The word "category" is already used by **Posts**. So we can't use it on our own Post Type. But there are many cases where we can't find more fitting word. Luckily, we got that covered:

    ...
    "taxonomy" => array(
      "label" => "Category",
      "slug" => "event_cat"
    )
    ...

This way, the front text says "Category" but the one registered is "event_cat".

**COLUMNS**

You can customize a column in any way you want by passing in a function.

    ...
    "columns" => array(
      "thumbnail",
      "title",
      "price",
      "discounted_price" => "show_discounted_price"
    )
    ...

    function show_discounted_price($post, $fields) {
      $discount = $fields["discount"];
      $price = $fields["price"];

      $total = ($price * $discount) / 100;
      $saving = $price - $total;

      return "Discounted price is " . $total . " - You save " . $saving;
    }

Column Function parameter:

`$post` - The Post data. You can call the title, content, etc.

`$fields` - All the custom fields in Array format.
