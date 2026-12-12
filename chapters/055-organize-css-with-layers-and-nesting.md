# Chapter 055 - Organize CSS with Layers and Nesting

## What you will learn

Cascade layers let a stylesheet define a deliberate priority order for groups of rules. CSS nesting keeps closely related component rules near one another.

## Core idea

Declare layer order near the start of the stylesheet. For normal declarations, later named layers take priority over earlier layers, while normal unlayered declarations outrank layered normal declarations. Nest related selectors only when the relationship remains easy to read; nesting should not create deep, highly specific selectors.

## Examples

```css
@layer reset, base, components, utilities;

@layer base {
  body { margin: 0; color: #24312a; font-family: system-ui, sans-serif; }
}

@layer components {
  .button { padding: .7rem 1rem; color: white; background: #174f3a; }
}
```

The layer list makes the intended order visible. Keep third-party styles in a lower-priority layer if that helps the project's override strategy. Avoid mixing layered and unlayered rules without understanding their precedence.

```css
@layer components {
  .card {
    padding: 1rem;
    border: 1px solid #cbd5ce;

    & h2 { margin-block-start: 0; }
    & a:hover { text-decoration-thickness: .15em; }
  }
}
```

The `&` represents the parent selector. The nested rules above correspond to `.card h2` and `.card a:hover`. Keep nesting shallow so the resulting selectors remain understandable.

## Solved exercises

**Question:** In the declared order `base, components, utilities`, which layer has higher priority for normal declarations: `base` or `components`?

**Answer:** `components` comes later, so its normal declaration has higher priority when the other cascade factors are equal.

**Exercise:** Place a base heading rule and a component card rule into separate named layers.

**Solution:**

```css
@layer base, components;
@layer base { h2 { font-size: 1.5rem; } }
@layer components { .card h2 { color: #174f3a; } }
```

## Solved coding challenge

**Challenge:** Create a clear layer order for base, components, and utilities. Nest a card title and hover state without deep nesting.

**Solution:**

```css
@layer base, components, utilities;
@layer base { body { font-family: system-ui, sans-serif; color: #24312a; } }
@layer components {
  .card {
    padding: 1rem;
    border: 1px solid #cbd5ce;
    & .card__title { margin-block-start: 0; }
    & .card__link:hover { color: #0d3828; }
  }
}
@layer utilities { .visually-hidden { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); } }
```

## Recap

- Use layer order to make rule priority intentional.
- Remember that unlayered normal styles outrank layered normal styles.
- Keep nested selectors shallow and predictable.

## References

- [MDN: CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
