# Chapter 042 - Use Semantic Elements for Specific Meaning

## What you will learn

HTML has elements for common meanings beyond headings and paragraphs. Choosing an element that describes the content helps browsers and assistive technology expose useful structure.

## Core idea

Semantic elements communicate what a piece of content means. Use `time` for dates and times, `abbr` for abbreviations, `address` for contact information related to an article or page, and `details` with `summary` for a disclosure the reader can open. Use `code` and `kbd` for code and keyboard input.

## Examples

```html
<article>
  <h1>Seed exchange</h1>
  <p>Meet <time datetime="2026-09-12T10:00">September 12 at 10 am</time>.</p>
  <p>Hosted by <abbr title="Green Corner Community Garden">GCCG</abbr>.</p>
  <address>Questions? Visit the garden welcome desk.</address>
</article>
```

The machine-readable `datetime` value is unambiguous even if the visible date is formatted for people. An abbreviation can expose its expanded meaning when needed.

```html
<details>
  <summary>What should I bring?</summary>
  <p>Bring labeled seeds and a small envelope.</p>
</details>
<p>Run <code>npm run build</code> in a terminal.</p>
<p>Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.</p>
```

`details` provides a built-in disclosure control. Code and key names are marked semantically rather than styled with unrelated generic elements.

## Solved exercises

**Question:** Why is `datetime="2026-09-12"` useful when the visible text says “September 12”?

**Answer:** The attribute gives software a consistent date value that is not dependent on the visible language or format.

**Exercise:** Mark up a disclosure that answers “Are beginners welcome?” with the answer “Yes, all experience levels are welcome.”

**Solution:**

```html
<details>
  <summary>Are beginners welcome?</summary>
  <p>Yes, all experience levels are welcome.</p>
</details>
```

## Solved coding challenge

**Challenge:** Write an event summary with a title, machine-readable date, one abbreviation, and a disclosure for what to bring.

**Solution:**

```html
<article>
  <h2>Autumn planting day</h2>
  <p><time datetime="2026-10-03T09:30">October 3 at 9:30 am</time></p>
  <p>Organized by <abbr title="Green Corner Community Garden">GCCG</abbr>.</p>
  <details>
    <summary>What should I bring?</summary>
    <p>Bring gardening gloves and a reusable water bottle.</p>
  </details>
</article>
```

## Recap

- Select elements by meaning, then style their appearance with CSS.
- Use machine-readable date values when dates matter.
- Native disclosure elements are useful for optional details.

## References

- [MDN: HTML semantic elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics#semantics_in_html)
