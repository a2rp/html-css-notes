# Chapter 026 - Design Responsive Components

## What you will learn

Responsive components adapt their internal spacing, alignment, and typography to the space they receive.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use flexible sizing, wrapping, and container-aware choices where useful. Ensure buttons remain reachable, text remains readable, and images do not overflow their containers.

## Examples

```css
.event-card { display: grid; grid-template-columns: 8rem minmax(0, 1fr); gap: 1rem; }
.event-card img { width: 100%; height: 100%; object-fit: cover; }
@media (max-width: 34rem) { .event-card { grid-template-columns: 1fr; } }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What happens to the event card below 34rem in this example?

**Solved answer:** It changes from a two-column layout to a single-column layout.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use flexible sizing, wrapping, and container-aware choices where useful. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a responsive call-to-action panel with a flexible text area and a button that can wrap below it.

**One complete solution:**

```css
.callout { display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap; padding: 1rem; }
.callout__text { flex: 1 1 16rem; }
.callout__action { flex: 0 0 auto; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 025 - Make Pages Responsive](025-make-pages-responsive.md) | [Next: Chapter 027 - Reuse Values with CSS Custom Properties](027-reuse-values-with-css-custom-properties.md)

## References

- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
