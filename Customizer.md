*(Since 0.7.0)*

WP Customizer can be accessed from Appearance > Customize. If you have worked on this before, you know how complex it is.

Here we provide a very simple way:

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


## Keep Value as Array

Each setting is saved as new row in wp_option table. To keep it clean, I prefer keeping all of my settings under one name.

Simply use array notation like shown below:

```php
...
$c->add_theme_mod( 'edje[background_color]', 'color' );
$c->add_theme_mod( 'edje[phone_no]', 'text' );
...

// to use it:

$edje = get_theme_mod( 'edje' );
echo $edje['background_color'];
```

### Adding Pencil Icon (Edit Shortcut)

![](http://cdn.setyono.net/edjewp/cust-sample-pencil.jpg)

Clicking the pencil will automatically open the section where that setting is located.

To add this, simply wrap the markup with ID selector of the same name.

```twig
<div id="phone_no">
  {{ fn('get_theme_mod', 'phone_no) }}
</div>
```

If the setting name is array notation like `edje[phone_no]`, the ID is `edje_phone_no`.