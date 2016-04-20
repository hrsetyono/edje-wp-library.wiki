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
- The **caret** (^) symbol at the end of `'price'` means that column can be clicked to be sorted asc/desc. By default, Title and Comments are sortable.

### Advanced Use

**COMPLEX CONTENT**

```php

```