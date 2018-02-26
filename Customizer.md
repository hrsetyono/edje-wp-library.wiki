*(Since 0.7.0)*

WP Customizer can be accessed from Appearance > Customize. If you have worked on this before, you know how complex it is.

Here we provide a very simple way:

```php
add_action( 'customize_register', 'add_header_settings' );
function add_header_settings( $wp_customize ) {
  $c = H::customizer( $wp_customize ); // init the class

  $c->add_section( 'header' );

  $c->add_option( 'head_code', 'code_editor htmlmixed' );
  $c->add_theme_mod( 'background_color', 'color' );
  $c->add_theme_mod( 'phone_no', 'text' );
}
```

**The result** looks like shown in screenshot below:

![Edje Customize Example](http://cdn.setyono.net/edjewp/cust-sample-header.jpg)

To use it in your theme, simply call:

```php
get_option( 'head_code' );  // if you use add_option()

get_theme_mod( 'phone_no' );  // if you use add_theme_mod()
```

## Option VS Theme Mod

**Option** is bound to the site. Value is kept when theme is changed. Suitable for use in plugin.

**Theme mod** is bound to the theme. Value is not kept when theme is changed. Suitable for use in theme.


## Control Types

There are two kind input types:

**1. STANDARD**

- text
- checkbox
- radio (require 'choices' argument)
- select (require 'choices' argument)
- textarea
- dropdown-pages
- email
- url
- number
- hidden
- date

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
- image
- color
- upload
- visual_editor
- code_editor (followed by language like `'code_editor javascript'`. Available options: clike, css, diff, htmlmixed, http, javascript, jsx, markdown, gfm, nginx, php, sass, shell, sql, xml, and yaml).


***


## Add to Existing Section

We have the following sections by default:

- **title_tagline** - Site Identity
- **static_front_page** - Homepage Settings
- **custom_css** - Additional CSS
- **header_image** - Header Image (if your theme supports [Custom Header](https://codex.wordpress.org/Custom_Headers))
- **background_image** - Background Image (if your theme supports [Custom Background](https://codex.wordpress.org/Custom_Backgrounds))
- **colors** - Colors (if your theme supports either Custom Header or Custom Background)

You can't add extra settings to "Menu" and "Widgets". The snippet below shows how to add setting to "Site Identity".

```php
add_action( 'customize_register', 'add_header_settings' );
function add_header_settings( $wp_customize ) {
  $c = H::customizer( $wp_customize );

  $c->set_section( 'title_tagline' ); // use set_section instead of add_section
  $c->add_theme_mod( 'mobile_logo', 'image' );
}
```

## Extra Configuration - Section

`add_section` has **optional** second parameter for extra configuration.

Available arguments are:

- **title** (string) - By default it uses the slug and capitalize it.
- **description** (string)
- **priority** (int) - Placement order. The default value of existing sections are: title_tagline (20), colors (40), header_image (60), background_image (80), static_front_page (120).

```php
...
$c->add-section( 'header', array(
  'title' => 'Header Config',
  'description' => 'Handles all configuration for Navigation and <HEAD>',
  'priority' => 10 // above "Site Identity"
) );
...
```

## Extra Configuration - Setting

Both `add_option` and `add_theme_mod` has **optional** third parameter for extra configuration.

Available arguments are:

- **label** (string) - By default it uses the slug and capitalize it.
- **description** (string)
- **priority** (int) - Placement order in the section. Top most is 0.
- **choices** (array) - Key-value pair for select and radio.
- **height**, **width** (int) - Only work on some types.
- **input_attrs** (array) - HTML input attribute.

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

## Keep Value as Array

Simply use array notation on name of the setting:

```php
...
$c->add_theme_mod( 'edje[background_color]', 'color' );
$c->add_theme_mod( 'edje[phone_no]', 'text' );
...

// to use it:

$edje = get_theme_mod( 'edje' );
echo $edje['background_color'];
```