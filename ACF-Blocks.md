> **Since**: 3.0.0  
> **Require**: ACF Pro 5.8

Register custom block using ACF. Must be used within `acf_init` action.

```
H::register_block( $slug, [$args] )
```

**$slug** (string) - The block's unique identifier.

- The name of the Template file should match this slug.
- All lower-case and use dash (-) instead of space.  

**$args** (array - optional ) - Available arguments are:

- **title** (string) - Block's name.  
  Default: `$slug` with first letter capitalized.

- **description** (string) - Block's description. Displayed in editor's sidebar.  
  Default: _Empty_

- **post_types** (array) - Where this block can be used.  
  Default: `[post, page]`

- **icon** (string) - Either [Dashicons](https://developer.wordpress.org/resource/dashicons) or raw SVG markup.  
  Default: `"dashicons-admin-post"`

  We recommend using SVG from [Material Icons](https://material.io/tools/icons/?style=outline). Download the file, open with notepad, then paste the content here enclosed with single quote.  
  
## Filter

```
apply_filters( "h/block_value/$slug", $block );
```

**$block** (object) - Current block data that you can modify

-----

## How to

### 1. Register the block via code

```php
// functions.php

add_action( 'acf/init', 'my_create_blocks' );

function my_create_blocks() {
  H::register_block( 'sample' );
}
```

### 2. Create ACF Fields and set Rules to Block

![](https://cdn.pixelstudio.id/wp-lib/acf-block-fields.jpg)

**IMPORTANT!**

We made modification on how the ACF fields are displayed. It's now on a Grid with 12 columns.  

The **Width** attribute is used to represent Column Size and accepts number between 1-12.  

So if you need 50% width, set the width to "6".

### 3. Create template file in your theme

If Timber is installed, template is placed in **views/acf-blocks/$slug.twig**.

```twig
{# views/acf-blocks/sample.twig #}

<section class="acf-block-sample alignwide">
  <h2>{{ block.title }}</h2>
  <img src="{{ block.image.url }}" alt="{{ block.image.alt }}">
  {{ block.content }}
</section>
```

If no Timber, template is placed in **acf-blocks/$slug.php**.

```html
<!-- acf-blocks/sample.php -->

<section class="acf-block-sample alignwide">
  <h2><?php echo $block->title; ?></h2>
  <img src="<?php $block->image['url']; ?>" alt="<?php $block->image['alt']; ?>">
  <?php echo $block->content; ?>
</section>
```

### 4. Done! Go test the new Block

Create a new Post or Page and add the new block. You should get something like this:

![](https://cdn.pixelstudio.id/wp-lib/acf-block-sample.jpg)