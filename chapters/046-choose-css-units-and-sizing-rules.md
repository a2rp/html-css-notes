# Chapter 046 - Choose CSS Units and Sizing Rules

## What you will learn

CSS uses different units for text, spacing, and layout. Choosing a suitable unit helps a page remain readable when text settings or viewport dimensions change.

## Core idea

Pixels are useful for fine details such as a thin border. `rem` scales from the root text size and is useful for consistent type and spacing. `em` is relative to the current element's font size. Percentages depend on a containing size. Viewport units depend on the viewport. Prefer flexible maximum widths for content instead of forcing a fixed page width.

## Examples

```css
html { font-size: 100%; }
body { font-size: 1rem; }
.article { max-width: 68ch; padding: 1.5rem; }
.article h1 { font-size: 2.25rem; }
.article h1 span { font-size: .7em; }
```

`rem` makes spacing and text sizes respond to the reader's root text setting. The `em` on the span is based on the heading's own computed font size.

```css
.hero { min-height: 60vh; padding: clamp(2rem, 8vw, 7rem) 1rem; }
.content { width: min(100%, 72rem); margin-inline: auto; }
.tile { width: 50%; min-width: 15rem; aspect-ratio: 4 / 3; }
```

Viewport units can help size a hero, but do not assume that viewport height always equals the visible space on every mobile browser. `min()`, `clamp()`, percentages, and `aspect-ratio` help create flexible bounds.

## Solved exercises

**Question:** When is `rem` often a better choice than a fixed pixel value for body text?

**Answer:** `rem` follows the root font size and can better respect a reader's text-size settings.

**Exercise:** Make a content column fill its parent when narrow and stop growing after 68 character units.

**Solution:**

```css
.reading-column { width: min(100%, 68ch); margin-inline: auto; }
```

## Solved coding challenge

**Challenge:** Create a responsive card with a flexible width, a readable maximum text width, scalable spacing, and a bounded heading size.

**Solution:**

```css
.card {
  width: min(100%, 40rem);
  padding: clamp(1rem, 4vw, 2rem);
  margin-inline: auto;
}
.card h2 { font-size: clamp(1.4rem, 2vw + 1rem, 2.25rem); }
.card p { max-width: 68ch; line-height: 1.6; }
```

## Recap

- Match the unit to the value's job and the user's scaling needs.
- Use intrinsic and bounded sizing to avoid rigid layouts.
- Test text zoom and narrow screens, not only the default viewport.

## References

- [MDN: CSS values and units](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
