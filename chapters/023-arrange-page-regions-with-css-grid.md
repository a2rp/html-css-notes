# Chapter 023 - Arrange Page Regions with CSS Grid

## What you will learn

Grid arranges items in rows and columns, making it useful for galleries, dashboards, and two-dimensional page layouts.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Define columns on the grid container and allow items to flow into rows. Flexible tracks such as `minmax()` can avoid overly narrow columns.

## Examples

```css
.gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr)); gap: 1rem; }
.gallery img { width: 100%; height: auto; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What does `1fr` represent in a grid track?

**Solved answer:** It represents a fraction of the available space after fixed and intrinsic sizing are considered.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Define columns on the grid container and allow items to flow into rows. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a responsive three-card layout that can reduce its column count as space shrinks.

**One complete solution:**

```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); gap: 1rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 022 - Align Components with Flexbox](022-align-components-with-flexbox.md) | [Next: Chapter 024 - Choose Reliable Layout Patterns](024-choose-reliable-layout-patterns.md)

## References

- [MDN: CSS Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids)
