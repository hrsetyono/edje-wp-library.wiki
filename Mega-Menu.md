![Edje WordPress - Mega Menu](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-4columns.jpg)

Create a large menu split into multiple columns.

⚠️ Requires: ACF Pro and Theme Support `h-mega-menu`

## Features

1. No custom walker. The mega menu can be echoed using the native `wp_nav_menu()`.
1. Shortcode now works inside menu items. This means you can easily insert any content into the menu.
1. Everything is just a standard WP Menu with a bit of ACF fields.

    ![Edje WordPress - Mega Menu Standard WP Menu](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-standard.jpg)

1. Choose between 2, 3, or 4 columns.  

    ![Edje WordPress - Mega Menu Settings 2 Columns](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-2col.jpg)

1. Child items become a "Column" and you can change its background color.

    ![Edje WordPress - Mega Menu Settings 2](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-2.jpg)

1. Grandchild items can have Descriptions, Icons, and Images. If you choose to use image, it will make the item non-clickable.

    ![Edje WordPress - Mega Menu Settings 3](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-3.jpg)

## How to Render

### With Widget

If you're using our [Header Builder](https://github.com/hrsetyono/edje-wp-library/wiki/Header-and-Footer-Builder), render it with "Navigation Menu" widget.

![Edje WordPress - Mega Menu Set in Widget](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-set-in-widget.jpg)

### With Code

If you're not using our Header Builder, simply render it with WordPress built-in function:

```php
wp_nav_menu([ 'menu' => 'Main Menu' ]);
```

## Styles and Scripts

This plugin doesn't provide any frontend CSS or JS because it's intended to be used alongside [Edje Theme](https://github.com/hrsetyono/edje-wp-theme).

If you want to use another theme, refer to these CSS files:

- [_header-footer.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_header-footer.sass)
- [_menu.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_menu.sass)
- [_menu-mega.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_menu-mega.sass)
- [_widgets.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_widgets.sass)

That CSS is intended to be used in Widget areas. If written manually, the markup looks like this:

```html
<header class="header-widgets header">
  <div class="widget-row">
    <ul class="widget-column">
      <li class="widget">
        <?php wp_nav_menu('main-menu'); ?>
      </li>
    </ul>

    <!-- Aligned right -->
    <ul class="widget-column">
      <li class="widget">
        <a class="button" href="/contact"> Contact Us </a>
      </li>
    </ul>
  </div>
</header>

<aside class="offcanvas">
  <div class="widget-row">
    <ul class="widget-column">
      <li class="widget">
        <?php wp_nav_menu('side-menu'); ?>
      </li>
    </ul>
  </div>
</aside>
```

Offcanvas is a hidden section that will appear when toggled using anchor with `href="#menu"`. Use this JS that handles both Offcanvas and Menu:

- [app.js](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/js/app.js)
- [_mega-menu.js](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/js/_mega-menu.js)