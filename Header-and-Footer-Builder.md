![Edje WordPress - Widget Builder](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/widget-builder.jpg)

> **Why not use the new Full Site Editor?**
> 
> Classic Widget is much simpler and easier to use. We don't want confuse clients any further.
> 
> Moreover, we want to avoid the headache of branching styles for a block in Body or in Header / Footer.

⚠️ Requirements: 

- ACF Pro
- Theme Support `h-widget-builder-v2`

We created these 8 widget areas:

- Header
- Subheader
- Header (Mobile)
- Subheader (Mobile)
- Footer Top
- Footer Middle
- Footer Bottom
- **Offcanvas** - Area outside the body that will appear when you click "Offcanvas Toggle" widget

We also added these custom widgets:

- **Buttons** - create one or more buttons
- **Logo** - insert the logo and link it to the Homepage.
- **Offcanvas Toggle** - create a link that opens the Offcanvas area.
- **Recent Posts** - show the latest X posts.
- **Socials** - create social media or address links.
- **Separator** (named `-----`) - split the area.
- **Dark Mode Toggle** - toggle between light or dark mode. Requires theme support `h-dark-toggle`.

## Rendering the Widgets

For Footer and Offcanvas, use the native `dynamic_sidebar()`:

```php
<div class="offcanvas">
  <a href="#menu">Close</a>

  <?php dynamic_sidebar('offcanvas'); ?>
</div>

<footer class="main-footer">
  <?php dynamic_sidebar('footer-top'); ?>
  <?php dynamic_sidebar('footer-middle'); ?>
  <?php dynamic_sidebar('footer-bottom'); ?>
</footer>
```

Header is a special case where we need to count the columns, so use this special function:

```php
<?php H::dynamic_header('subheader'); ?>
<?php H::dynamic_header('header'); ?>
<?php H::dynamic_header('subheader-mobile'); ?>
<?php H::dynamic_header('header-mobile'); ?>
```

### Widget Styles

For a sample styling, refers to these CSS files in [Edje Theme](https://github.com/hrsetyono/edje-wp-theme):

- [_header-footer.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_header-footer.sass)
- [_widgets.sass](https://github.com/hrsetyono/edje-wp-theme/blob/master/assets/css/components/_widgets.sass)

### Widget Scripts

We only need script to toggle Offcanvas.

```js
const myOffcanvas= {
  init() {
    this.toggle();
    this.close();
    this.preventClose();
  },

  /**
   * Open or close the offcanvas menu
   */
  toggle() {
    const $menuLinks = document.querySelectorAll('[href="#menu"]');
    $menuLinks.forEach(($link) => {
      $link.addEventListener('click', (e) => {
        e.preventDefault();
        e.stopPropagation();
        document.querySelector('body').classList.toggle('has-active-offcanvas');
      });
    });
  },

  /**
   * Close offcanvas when clicking outside it
   */
  close() {
    document.addEventListener('click', () => {
      document.querySelector('body').classList.remove('has-active-offcanvas');
    });
  },

  preventClose() {
    const $offcanvas = document.querySelector('.offcanvas');

    if ($offcanvas) {
      $offcanvas.addEventListener('click', (e) => {
        e.stopPropagation();
      });
    }
  },
};

document.addEventListener('DOMContentLoaded', () => {
  myOffcanvas.init();
});
```

## Dark Mode

Dark Toggle widget requires the theme support `h-dark-toggle`.

### Dark Mode Styles

This plugin doesn't provide the CSS and JS since it's intended to be used with [Edje Theme](https://github.com/hrsetyono/edje-wp-theme).

If you are using this in another theme, add these styles (in Sass format):

```sass
body.h-is-dark
  filter: invert(100%) hue-rotate(180deg)

  // invert back the image
  img
    filter: invert(100%) hue-rotate(180deg) brightness(1.2)

  // image that you want to stay inverted
  .wp-block-site-logo img,
  .my-icon
    filter: none

// Fix weird positioning bug with adminbar when <body> has filter
html[lang]
  margin-top: 0 !important
#wpadminbar
  position: sticky
  
  body.h-is-dark &
    filter: invert(100%) hue-rotate(180deg) 

.h-dark-toggle
  cursor: pointer
  display: flex
  align-items: center
  row-gap: 0.25rem
  column-gap: 0.25rem

  span
    text-transform: uppercase
    font-size: 12px
    font-weight: 700

  input[type="checkbox"]
    display: none


.h-dark-toggle__switch
  --width: 44px
  --height: 24px
  --padding: 4px

  display: block
  overflow: hidden
  position: relative
  background-color: black
  width: var(--width)
  height: var(--height)
  border: 1px solid white
  border-radius: 1rem

  &:focus
    box-shadow: 0 0 0 2px white

  &::before
    content: ""
    position: absolute
    z-index: 3
    display: inline-block
    background-color: white

    width: calc(var(--height) - var(--padding) - var(--padding))
    height: calc(var(--height) - var(--padding) - var(--padding))
    top: 50%
    left: var(--padding)
    border-radius: 50%
    transform: translateY(-50%)
    transition: all .25s ease-in-out
  
    input:checked + &
      transform: translateY(-50%) translateX(calc(var(--width) / 2 - var(--padding) / 2))

  // turn the circle into crescent
  &::after
    content: ""
    position: absolute
    top: 50%
    left: 0
    z-index: 2

    display: inline-block
    background-color: black
    transition: all .25s ease-in-out
    transform: translateY(-50%)

    width: 1px
    height: 1px
    border-radius: 50%

    body.h-is-dark &
      z-index: 4
      width: calc(var(--width) * 0.7)
      height: calc(var(--width) * 0.7)
```

### Dark Mode Scripts

```js
const myDarkMode = {
  init() {
    this.clickListener();
    this.tabindexListener();
  },

  /**
   * Click listener for dark mode toggle
   */
  clickListener() {
    const $darkToggles = document.querySelectorAll('.h-dark-toggle input[type="checkbox"]');
    if ($darkToggles.length <= 0) { return; }

    $darkToggles.forEach(($t) => {
      $t.addEventListener('change', (e) => {
        this.toggle(e.currentTarget.checked);
      });
    });
  },

  /**
   * Keyboard listener for dark mode toggle
   */
  tabindexListener() {
    const $darkSwitches = document.querySelectorAll('.h-dark-toggle__switch');

    $darkSwitches.forEach(($s) => {
      $s.addEventListener('keyup', (e) => {
        if (e.key === 'Enter' || e.keyCode === 13) {
          const $checkbox = e.currentTarget.closest('.h-dark-toggle').querySelector('input[type="checkbox"]');
          $checkbox.checked = !$checkbox.checked;
          this.toggle($checkbox.checked);
        }
      });
    });
  },

  /**
   * Toggle the body class and cache the variable
   */
  toggle(isChecked) {
    document.querySelector('body').classList.toggle('h-is-dark', isChecked);

    // the checker for this is outputed into wp_body_open() by Edje WP Library
    localStorage.setItem('hDarkMode', isChecked);
  },
};

document.addEventListener('DOMContentLoaded', () => {
  myDarkMode.init();
});

```