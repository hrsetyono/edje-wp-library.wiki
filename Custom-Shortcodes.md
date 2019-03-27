## Responsive Grid

Wrap content with Edje's CSS Grid.

```
[grid $sizes $state] ... [/grid]
```

- **$sizes** - Column size between 1 to 12. Can specify mobile column with dash like `8-6` (meaning 8 on desktop, 6 on mobile).
- **$state** (string, optional) - Whether to `open` or `close` the grid's wrapper. Default: `open`.

**EXAMPLE**

```
[grid 8-6]
  ....
[/grid][grid 4-6 close]
  ....
[/grid]
```

**RESULT**

```html
<h-grid>
  <div class="large-8 small-6">
    ...
  </div>
  <div class="large-4 small-6">
    ...
  </div>
</h-grid>
```

## Button

```
[button $class] link [/button]
```

- **$class** (string, optional) - Extra class name, will be prefixed with "button--".

**EXAMPLE**

```
[button line] <a href="...">Click Me</a> [/button]
```

**RESULT**

```html
<a class="button button--line" href="..."> Click Me </a>
```