## Add to Existing Section

We have the following sections by default:

- **title_tagline** - Site Identity
- **static_front_page** - Homepage Settings
- **custom_css** - Additional CSS
- **header_image** - Header Image (if your theme supports [Custom Header](https://codex.wordpress.org/Custom_Headers))
- **background_image** - Background Image (if your theme supports [Custom Background](https://codex.wordpress.org/Custom_Backgrounds))
- **colors** - Colors (if your theme supports either Custom Header or Custom Background)

You can't add extra settings to "Menu" and "Widgets".

The snippet below shows how to add setting to "Site Identity" section:

```php
add_action( 'customize_register', 'my_customize_register' );

function my_customize_register( $wp_customize ) {
  $c = H::customizer( $wp_customize );

  $c->set_section( 'title_tagline' ); // use set_section instead of add_section
  $c->add_theme_mod( 'mobile_logo', 'image' );
}
```

## Extra Configuration - Section

`add_section` has **optional** second parameter. Available arguments are:

- **title** (string) - By default it uses the slug and capitalize it.
- **description** (string)
- **priority** (int) - Placement order. The default value of existing sections are: title_tagline (20), colors (40), header_image (60), background_image (80), static_front_page (120).

```php
...
$c->add_section( 'header', array(
  'title' => 'Header Config',
  'description' => 'Handles all configuration for Navigation and <HEAD>',
  'priority' => 10 // above "Site Identity"
) );
...
```
