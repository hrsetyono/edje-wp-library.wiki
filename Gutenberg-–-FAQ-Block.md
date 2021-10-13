![Edje WordPress - Comment Markdown](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/gutenberg-faq-block2.jpg)

Enable it by adding this theme support:

```php
add_theme_support( 'h-faq-block-v2' );
```

## Features

1. **Auto JSON-LD Schema** - It automatically combines all FAQ block into [Schema data](https://schema.org/FAQPage).  

    It will make your FAQ content appear like this in Google:

    ![](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/gutenberg-faq-google.jpg)

1. **Modern Markup** - It uses `<details>` element and the color chosen is applied as CSS Variable.

    ```html
    <details class="wp-block-h-faq" style="--faqTitleColor:#ffffff; --faqTitleBg:#197d62">
      <summary class="h-faq-question">The question</summary>
      <div class="h-faq-answer">
        <p>The answer</p>
        <p>...</p>
      </div>
    </details>
    ```

## Styling

This plugin doesn't come with the front-end CSS. If you want a similar style with the admin one, here you go:

SASS Format:

```sass
.wp-block-h-faq
  --faqTitleBg: #e5e5e5
  --faqTitleColor: inherit

  border: 2px solid var(--faqTitleBg)
  border-radius: 4px

.h-faq-question
  display: flex
  align-items: center

  cursor: pointer
  padding: 0.75rem 1rem
  background-color: var(--faqTitleBg)
  font-size: 18px
  color: var(--faqTitleColor)
  line-height: 1

  transition: all .25s ease-in-out

  &:hover
    opacity: .8
  &:active
    transition: none
    transform: translateY(1px)

  &::-webkit-details-marker
    display: none

  &::before
    content: "+"
    display: inline-block
    margin-right: 0.75rem
    font-family: Consolas,SFMono-Regular,Liberation Mono,Menlo,Courier,monospace

    [open] &
      content: "-"
  
  [open] &
    opacity: 1


.h-faq-answer
  padding: 1rem 1.5rem

  p + p
    margin-top: 1rem
```

CSS Format

```css
.wp-block-h-faq {
  --faqTitleBg: #e5e5e5;
  --faqTitleColor: inherit;
  border: 2px solid var(--faqTitleBg);
  border-radius: 4px;
}

.h-faq-question {
  display: flex;
  align-items: center;
  cursor: pointer;
  padding: 0.75rem 1rem;
  background-color: var(--faqTitleBg);
  font-size: 18px;
  color: var(--faqTitleColor);
  line-height: 1;
  transition: all 0.25s ease-in-out;
}
.h-faq-question:hover {
  opacity: 0.8;
}
.h-faq-question:active {
  transition: none;
  transform: translateY(1px);
}
.h-faq-question::-webkit-details-marker {
  display: none;
}
.h-faq-question::before {
  content: "+";
  display: inline-block;
  margin-right: 0.75rem;
  font-family: Consolas, SFMono-Regular, Liberation Mono, Menlo, Courier, monospace;
}
[open] .h-faq-question::before {
  content: "-";
}
[open] .h-faq-question {
  opacity: 1;
}

.h-faq-answer {
  padding: 1rem 1.5rem;
}
.h-faq-answer p + p {
  margin-top: 1rem;
}
```