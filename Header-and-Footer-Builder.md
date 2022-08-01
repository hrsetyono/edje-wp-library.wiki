> ⚠️ This feature requires ACF Pro

![Edje WordPress - Widget Builder](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/widget-builder.jpg)

We created these 8 widget areas:

- Header
- Subheader
- Header (Mobile)
- Subheader (Mobile)
- Footer Top
- Footer Middle
- Footer Bottom
- **Offcanvas** - Area outside the body that will appear when you click an anchor with `#menu` as its href.

We also added these custom widgets:

- **Buttons** - create one or more buttons
- **Logo** - insert the logo and link it to the Homepage.
- **Offcanvas Toggle** - create a link that opens the Offcanvas area.
- **Recent Posts** - show the latest X posts.
- **Socials** - create social media or address links.
- **Separator** (named `-----`) - split the area.
- **Dark Mode Toggle** - toggle between light or dark mode. Requires theme support `h-dark-toggle`.

## Rendering the Widgets

For Footer and Offcanvas, simply use the native `dynamic_sidebar()`

```php
<div class="offcanvas">
  <a href="#close-offcanvas">Close</a>

  <?php dynamic_sidebar('offcanvas'); ?>
</div>

<footer class="main-footer">
  <?php dynamic_sidebar('offcanvas'); ?>
<?php dynamic_sidebar('offcanvas'); ?>
</footer>
```

```php
<?php
$headers = [
  'subheader' => H::dynamic_sidebar('subheader'),
  'header' => H::dynamic_sidebar('header'),
  'subheader-mobile' => H::dynamic_sidebar('subheader-mobile'),
  'header-mobile' => H::dynamic_sidebar('header-mobile'),
];

$offcanvas = H::dynamic_sidebar('offcanvas');
?>

<?php foreach ($headers as $id => $header): ?>
  <?php if ($header['widgets']): ?>
    <header
      class="header-widgets <?= $id ?>"
      data-columns="<?= $header['columns'] ?>"
      role="navigation"
    >
      <div class="widget-row">
        <ul class="widget-column">
          <?= $header['widgets'] ?>
        </ul>
      </div>
    </header>
  <?php endif; ?>
<?php endforeach; ?>

<?php if ($offcanvas): ?>
  <div class="offcanvas" role="navigation">
    <ul class="offcanvas__inner-wrapper">
      <?= $offcanvas['widgets'] ?>
    </ul>
    <a href="#menu">
      <svg xmlns="http://www.w3.org/2000/svg" width="50" height="30" viewBox="0 0 320 512"><path d="M207.6 256l107.72-107.72c6.23-6.23 6.23-16.34 0-22.58l-25.03-25.03c-6.23-6.23-16.34-6.23-22.58 0L160 208.4 52.28 100.68c-6.23-6.23-16.34-6.23-22.58 0L4.68 125.7c-6.23 6.23-6.23 16.34 0 22.58L112.4 256 4.68 363.72c-6.23 6.23-6.23 16.34 0 22.58l25.03 25.03c6.23 6.23 16.34 6.23 22.58 0L160 303.6l107.72 107.72c6.23 6.23 16.34 6.23 22.58 0l25.03-25.03c6.23-6.23 6.23-16.34 0-22.58L207.6 256z"/></svg>
      <span>Close</span>
    </a>
  </div>
<?php endif; ?>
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

### Dark Mode JavaScript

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