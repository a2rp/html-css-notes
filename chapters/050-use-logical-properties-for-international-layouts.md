# Chapter 050 - Use Logical Properties for International Layouts

## What you will learn

Logical CSS properties describe layout by writing direction rather than by physical left, right, top, and bottom edges. This makes shared styles easier to adapt to right-to-left languages and other writing modes.

## Core idea

Use `margin-inline`, `padding-block`, `inset-inline-start`, `border-block-end`, and `text-align: start` when the intent follows the content's writing direction. Set the correct document language and direction in HTML when the page needs them.

## Examples

```html
<html lang="ar" dir="rtl">
  <body>
    <main><h1>عنوان الصفحة</h1><p>هذا مثال على محتوى من اليمين إلى اليسار.</p></main>
  </body>
</html>
```

`lang` identifies the human language and `dir` establishes text direction. The browser can then handle bidirectional text as intended.

```css
.card { padding-inline: 1rem; padding-block: 1.25rem; border-inline-start: .25rem solid #174f3a; }
.card__icon { margin-inline-end: .5rem; }
.badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; }
```

The inline and block edges adapt to writing mode. In a right-to-left context, inline start and end switch sides without a second stylesheet.

## Solved exercises

**Question:** Why is `margin-inline-start` more adaptable than `margin-left` for text that may be right-to-left?

**Answer:** Inline start follows the text direction, while physical left always means the left edge of the screen.

**Exercise:** Replace a left border and left padding with logical properties.

**Solution:**

```css
.notice { border-inline-start: .25rem solid #174f3a; padding-inline-start: 1rem; }
```

## Solved coding challenge

**Challenge:** Create a card with an icon, a directional accent border, and a badge at the inline end. Make the markup declare a right-to-left language.

**Solution:**

```html
<section class="card" lang="ar" dir="rtl">
  <span class="badge">جديد</span>
  <p><span class="icon" aria-hidden="true">✿</span> محتوى البطاقة</p>
</section>
```

```css
.card { position: relative; padding-inline: 1rem; padding-block: 1.25rem; border-inline-start: .25rem solid #174f3a; }
.icon { margin-inline-end: .5rem; }
.badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; }
```

## Recap

- Prefer logical edges when layout follows reading direction.
- Set language and direction on the relevant document or section.
- Test mixed-direction text, numbers, icons, and controls in context.

## References

- [MDN: CSS logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values)
