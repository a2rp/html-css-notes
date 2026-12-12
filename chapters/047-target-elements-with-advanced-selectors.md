# Chapter 047 - Target Elements with Advanced Selectors

## What you will learn

Advanced selectors target elements by attributes, relationships, and interaction state. Pseudo-elements style a part of an element or generated decoration.

## Core idea

Use a selector that explains why an element should receive a style. Combinators express relationships: a space selects descendants, `>` selects direct children, `+` selects the next sibling, and `~` selects later siblings. Pseudo-classes select states or structural positions. Pseudo-elements style generated or specialized parts.

## Examples

```css
/* Attribute and relationship selectors */
input[type="email"] { border-color: #536b5b; }
nav > a { padding: .5rem; }
h2 + p { margin-block-start: 0; }
li:nth-child(odd) { background: #f2f6f3; }
```

These rules select by an input attribute, direct parent-child relationship, adjacent sibling, and odd list position. Choose relational selectors carefully so future markup changes do not accidentally change the target.

```css
button:not([disabled]):hover { background: #0d3828; }
input:focus-visible { outline: 3px solid #b34b15; }
.menu a::before { content: "• "; }
::selection { color: white; background: #174f3a; }
```

Pseudo-classes such as `:hover` and `:focus-visible` describe state. Pseudo-elements such as `::before` and `::selection` target generated or specialized parts. Do not put essential information only in generated content.

## Solved exercises

**Question:** Which selector selects only direct `li` children of `.menu`?

**Answer:** `.menu > li` selects direct children. `.menu li` would also select nested list items.

**Exercise:** Add a visible outline only when a link receives keyboard focus.

**Solution:**

```css
a:focus-visible { outline: 3px solid #b34b15; outline-offset: 3px; }
```

## Solved coding challenge

**Challenge:** Style required fields, the focused field, alternating table rows, and a decorative marker before each item. Do not hide essential information in generated text.

**Solution:**

```css
input[required], select[required] { border-inline-start: .25rem solid #174f3a; }
input:focus-visible, select:focus-visible { outline: 3px solid #b34b15; outline-offset: 2px; }
tbody tr:nth-child(even) { background: #f2f6f3; }
.steps li::marker { color: #174f3a; font-weight: 700; }
```

## Recap

- Use combinators to express relationships in the document tree.
- Use pseudo-classes for states and structural patterns.
- Keep essential content in HTML rather than generated CSS content.

## References

- [MDN: CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
