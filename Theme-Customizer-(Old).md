> This is the documentation for version <3.7.0. [Click here for latest doc](https://github.com/hrsetyono/edje-wp-library/)

**Customizer** can be accessed from Appearance > Customize. 

If you have worked on this before, you know how complex it is. We tried our best simplifying it.

**TABLE OF CONTENTS**

- [Add New Section](#add-new-section)
- [Add Option or Theme Mod](#add-option-or-theme-mod)
- [Get Option or Theme Mod](#get-option-or-theme-mod)
- [Use Existing Section](#use-existing-section)
- [Store Settings as Array](#store-settings-as-array)
- [Adding Shortcut](#adding-shortcut)

-----

## Add New Section

```php
$c->add_section( $slug, <$args> );
```

- **$slug** (string) - The section's unique identifier.
- **$args** (array) - _Optional_. Available arguments are:
    - **title** (string) - By default it uses the slug and capitalize it.
    - **description** (string)
    - **priority** (int) - Placement order.

**EXAMPLE**

```php
add_action( 'customize_register', 'my_customize_register' );

function my_customize_register( $wp_customize ) {
  $c = H::customizer( $wp_customize ); // init the class

  $c->add_section( 'header' );

  $c->add_option( 'head_code', 'code_editor htmlmixed' );
  $c->add_theme_mod( 'background_color', 'color' );
  $c->add_theme_mod( 'phone_no', 'text' );
}
```

The code above will create new Section called "Header". Then it puts three new settings as shown in the screenshot below.

![Edje Customize Example](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/cust-sample-header.jpg)

-----

## Add Option or Theme Mod

**Option** is bound to the site. Value is kept when theme is changed. Suitable for use in plugin.

**Theme mod** is bound to the theme. Value is not kept when theme is changed. Suitable for use in theme.

```php
$c->add_option( $slug, $input_type, <$args> );
$c->add_theme_mod( $slug, $input_type, <$args> );
```

- **$slug** (string) - The setting's unique identifier.
- **$input_type** (string) - Refer to the table below.
- **$args** (array) - _Optional_. Available arguments are:
    - **label** (string) - By default it uses the slug and capitalize it.
    - **description** (string)
    - **priority** (int) - Placement order in the section. Top most is 0.
    - **choices** (array) - Key-value pair for select and radio.
    - **height**, **width** (int) - Only work on some types.
    - **input_attrs** (array) - HTML native attribute.

**STANDARD INPUT**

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

**SPECIAL INPUT**

| Type | Information |
| --- | --- |
| image | |
| cropped_image | Has option to crop image, [detail here](https://make.wordpress.org/core/2015/07/16/new-customizer-media-controls-in-4-3-and-4-2/) |
| color | |
| upload | |
| visual_editor | |
| code_editor | Followed by language like `'code_editor javascript'`. Available language: clike, css, diff, htmlmixed, http, javascript, jsx, markdown, gfm, nginx, php, sass, shell, sql, xml, and yaml). |


**EXAMPLE**

```php
$c->add_theme_mod( 'site_font', 'select', array(
  'label' => 'Font Family',
  'description' => 'Choose the main body font',
  'choices' => array(
    'arial' => 'Arial',
    'open_sans' => 'Open Sans',
    'helvetica' => 'Helvetica',
  ),
) );
```

-----

## Get Option or Theme Mod

```php
get_option( $slug );
get_theme_mod( $slug );
```

Simple.

-----

## Use Existing Section

```php
$c->set_section( $slug );
```

Below are all the default sections:

| Slug | Display Name | Priority | Notes |
| --- | --- | --- | --- |
| title_tagline | Site Identity | 20 | |
| colors| Colors | 40 | Require either theme support Custom Header or Custom Background |
| header_image| Header Image | 60 | Require theme support [Custom Header](https://codex.wordpress.org/Custom_Headers) |
| background_image| Background Image | 80 | Require theme support [Custom Background](https://codex.wordpress.org/Custom_Backgrounds) |
| static_front_page| Homepage Settings | 120 |
| custom_css | Additional CSS| ? |

You can't add extra settings to "Menu" and "Widgets".

**EXAMPLE**

Add new setting to "Site Identity" section:

```php
add_action( 'customize_register', 'my_customize_register' );

function my_customize_register( $wp_customize ) {
  $c = H::customizer( $wp_customize );

  $c->set_section( 'title_tagline' );
  $c->add_theme_mod( 'mobile_logo', 'image' );
}
```

-----

## Store Settings as Array

Each setting is saved as new row in `wp_option` table which can get messy. To keep all your custom settings in 1 row, use array notation as the slug.

**EXAMPLE**

```php
$c->add_theme_mod( 'my[background_color]', 'color' );
$c->add_theme_mod( 'my[phone_no]', 'text' );

// to get the value:

$setting = get_theme_mod( 'my' );
echo $setting['background_color'];
```

-----

## Adding Shortcut

![](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/cust-sample-pencil.jpg)

In Customizer Preview, you can add that Pencil icon. If you click it, it will automatically open the section where that setting is located.

Simply add the setting's slug as ID:

```twig
<div id="phone_no">
  {{ fn('get_theme_mod', 'phone_no) }}
</div>
```

If the setting name is array notation like `my[phone_no]`, the ID is `my_phone_no`.