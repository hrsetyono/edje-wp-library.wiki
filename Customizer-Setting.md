## Input Types

There are two kind of input types:

**1. STANDARD**

| Type | Information |
| ---      | ---       |
| text  | |
| checkbox | |
| radio  | require `choices` argument |
| select  | require `choices` argument |
| textarea | |
| dropdown-pages | |
| email | |
| url | |
| number | |
| hidden | |
| date | |

Example with choices arguments:

```php
...
$c->add_theme_mod( 'site_font', 'select', array(
  'choices' => array(
    'arial' => 'Arial', // key-value pair
    'open_sans' => 'Open Sans',
    'helvetica' => 'Helvetica',
  )
) );
...
```

**2. SPECIAL**

| Type | Information |
| --- | --- |
| image | |
| cropped_image | Has option to crop image, [detail here](https://make.wordpress.org/core/2015/07/16/new-customizer-media-controls-in-4-3-and-4-2/) |
| color | |
| upload | |
| visual_editor | |
| code_editor | Followed by language like `'code_editor javascript'`. Available language: clike, css, diff, htmlmixed, http, javascript, jsx, markdown, gfm, nginx, php, sass, shell, sql, xml, and yaml). |


## Extra Configuration - Setting

Both `add_option` and `add_theme_mod` has **optional** third parameter. Available arguments are:

- **label** (string) - By default it uses the slug and capitalize it.
- **description** (string)
- **priority** (int) - Placement order in the section. Top most is 0.
- **choices** (array) - Key-value pair for select and radio.
- **height**, **width** (int) - Only work on some types.
- **input_attrs** (array) - HTML native attribute.

```php
...
$c->add_theme_mod( 'products_per_page', 'number', array(
  'label' => 'Products per Page',
  'description' => 'Amount of products shown in a page',
  'priority' => 0,
  'input_attrs' => array(
    'class' => 'input-large',
    'max' => 20,
    'min' => 8,
    'step' => 2
  ),
) );
...
```
