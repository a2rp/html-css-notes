# Chapter 048 - Adapt to Screen Preferences and Print

## What you will learn

Media queries let CSS adapt to viewport conditions and user preferences. They are useful for responsive layouts, dark color schemes, reduced motion, and print styles.

## Core idea

Choose a breakpoint when the content no longer fits comfortably. Use preference queries to respect settings a person has already chosen. Keep the base page usable when a query is unsupported or when styles are printed.

## Examples

```css
.layout { display: grid; grid-template-columns: 2fr 1fr; gap: 2rem; }
@media (max-width: 48rem) {
  .layout { grid-template-columns: 1fr; }
  .sidebar { border-block-start: 1px solid #cbd5ce; }
}
```

The layout begins with two columns and changes when the available width becomes too narrow. Choose the breakpoint by checking the content, not by matching a device label.

```css
:root { color-scheme: light; --surface: #fff; --ink: #24312a; }
@media (prefers-color-scheme: dark) {
  :root { color-scheme: dark; --surface: #17211b; --ink: #eef4ef; }
}
body { color: var(--ink); background: var(--surface); }

@media print {
  nav, .screen-only { display: none; }
  body { color: #000; background: #fff; }
  a { color: #000; text-decoration: underline; }
}
```

Preference queries respond to operating-system settings. Print rules remove controls that do not help on paper and preserve readable link text.

## Solved exercises

**Question:** Should you add a breakpoint just because a new phone model exists?

**Answer:** No. Add a breakpoint when the content or layout needs a different arrangement.

**Exercise:** Disable decorative transitions when the user requests reduced motion.

**Solution:**

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; transition-duration: .01ms !important; }
}
```

For a production stylesheet, prefer targeted overrides where possible. The broad rule above is a compact lesson example, not a reason to override every animation in every component blindly.

## Solved coding challenge

**Challenge:** Make an article grid collapse on narrow screens, use a dark surface when requested, and hide its navigation when printed.

**Solution:**

```css
:root { --surface: #fff; --ink: #24312a; }
.article-layout { display: grid; grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr); gap: 2rem; }
@media (max-width: 48rem) { .article-layout { grid-template-columns: 1fr; } }
@media (prefers-color-scheme: dark) { :root { --surface: #17211b; --ink: #eef4ef; } }
body { color: var(--ink); background: var(--surface); }
@media print { nav { display: none; } body { color: #000; background: #fff; } }
```

## Recap

- Use content-driven breakpoints.
- Respect reduced-motion and color-scheme preferences.
- Review the printed page instead of assuming screen styles work on paper.

## References

- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
