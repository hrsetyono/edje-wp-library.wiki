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
get_option( 'head_code' );
// or
get_theme_mod( 'phone_no' );
```

## Option VS Theme Mod

**Option** is bound to the site. Value is kept when theme is changed. Suitable for use in plugin.

**Theme mod** is bound to the theme. Value is not kept when theme is changed. Suitable for use in theme.

## Add to Existing Section

We have the following sections by default:

- title_tagline (Site Identity)
- static_front_page (Homepage Settings)
- custom_css (Additional CSS)

You can't add extra settings to "Menu" and "Widgets". The snippets below show how to add setting to "Site Identity".

```php
add_action( 'customize_register', 'add_header_settings' );
function add_header_settings( $wp_customize ) {
  $c = H::customizer( $wp_customize );

  $c->set_section( 'title_tagline' ); // use set_section instead of add_section
  $c->add_theme_mod( 'mobile_logo', 'image' );
}
```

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

Extra arguments are passed as third parameter:

```php
$c->add_theme_mod( 'site_font', 'radio', array(
  'choices' => array(
    'arial' => 'Arial', // key-value pair
    'open_sans' => 'Open Sans',
    'helvetica' => 'Helvetica',
  )
) );
```

**2. SPECIAL**
- image
- color
- upload
- code_editor (followed by language like **'code_editor javascript'**. Available options: clike, css, diff, htmlmixed, http, javascript, jsx, markdown, gfm, nginx, php, sass, shell, sql, xml, and yaml).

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