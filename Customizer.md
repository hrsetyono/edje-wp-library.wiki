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

For more detail, check out the Wiki sidebar for more articles about this.

## Option VS Theme Mod

**Option** is bound to the site. Value is kept when theme is changed. Suitable for use in plugin.

**Theme mod** is bound to the theme. Value is not kept when theme is changed. Suitable for use in theme.