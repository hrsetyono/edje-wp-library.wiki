> **Since**: 3.0.0  
> **Require**: ACF Pro 5.8

Register custom block using ACF. Must be used within `acf_init` action.

```
H::register_block( $slug, [$args] )
```

**$slug** (string) - The block's unique identifier.

- The name of the Template file should match this slug.
- All lower-case and use dash (-) instead of space.  

**$args** (array / optional ) - Available arguments are:

- **title** (string) - Block's name.  
  Default: `$slug` with first letter capitalized.

- **description** (string) - Block's description. Displayed in editor's sidebar.  
  Default: _Empty_

- **post_types** (array) - Where this block can be used.  
  Default: `[post, page]`

- **icon** (string) - Either [Dashicons](https://developer.wordpress.org/resource/dashicons) or raw SVG markup.  
  Default: `"dashicons-admin-post"`

  We recommend using SVG from [Material Icons](https://material.io/tools/icons/?style=outline). Download the file, open with notepad, then paste the content here enclosed with single quote.  

-----

## How to Use

1. Register the block via code

    ```php
    // functions.php

    add_action( 'acf/init', 'my_create_blocks' );

    function my_create_blocks() {
      H::register_block( 'sample' );
    }
    ```

1. Create ACF Fields and set Rules to Block

    ![](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/acf-block-fields.jpg)

    **IMPORTANT!**

    We made modification on how the ACF fields are displayed. It's now on a Grid with 12 columns.  

    The **Width** attribute is used to represent Column Size and accepts number between 1-12.  

    So if you need 50% width, set the width to "6".

1. Create template file in your theme.

    - If Timber is installed, it will use the template in **views/acf-blocks/$slug.twig**.

      ```twig
      <section class="acf-block-sample align{{ block.align }}">
        <h2>{{ title }}</h2>
        <img src="{{ image.url }}" alt="{{ image.alt }}">
        {{ content }}
      </section>
      ```

    - If Timber isn't installed, it will use the template in **acf-blocks/$slug.php**. All fields are stored in `$block` object.

      ```html
      <section class="acf-block-sample align<?php echo $block->block['align']; ?>">
        <h2><?php echo $block->title; ?></h2>
        <img src="<?php $block->image['url']; ?>" alt="<?php $block->image['alt']; ?>">
        <?php echo $block->content; ?>
      </section>
      ```

1. Done! Go test the new Block

    Create a new Post or Page and add the new block. You should get something like this:

    ![](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/acf-block-sample.jpg)

-----

## Hooks

### 1. Modify Block data before being passed to template

```php
apply_filters( "h/block_value/$slug", $block );
```

- **$block** (array) - All fields data in that block.

**EXAMPLE**

```php
add_filter( 'h/block_value/sample', function( $block ) {

  // Do something...

  return $block;
} );
```