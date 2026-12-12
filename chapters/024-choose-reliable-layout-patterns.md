# Chapter 024 - Choose Reliable Layout Patterns

## What you will learn

Common patterns include a centered content column, a sidebar with main content, a card grid, and a sticky header. A layout should reflect content relationships.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use grid for page-level columns, flexbox for one-dimensional alignment, and normal flow for reading order. Set minimum sizes carefully so long words and controls do not overflow.

## Examples

```css
.page { display: grid; grid-template-columns: minmax(0, 1fr) 18rem; gap: 2rem; }
@media (max-width: 48rem) { .page { grid-template-columns: 1fr; } }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why use `minmax(0, 1fr)` instead of a bare `1fr` for a content track?

**Solved answer:** The zero minimum allows the track to shrink below its min-content size and helps prevent overflow.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use grid for page-level columns, flexbox for one-dimensional alignment, and normal flow for reading order. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Build a main-content plus sidebar pattern that becomes one column below 48rem.

**One complete solution:**

```css
.layout { display: grid; grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr); gap: 1.5rem; }
@media (max-width: 48rem) { .layout { grid-template-columns: 1fr; } }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 023 - Arrange Page Regions with CSS Grid](023-arrange-page-regions-with-css-grid.md) | [Next: Chapter 025 - Make Pages Responsive](025-make-pages-responsive.md)

## References

- [MDN: CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
