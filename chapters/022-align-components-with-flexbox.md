# Chapter 022 - Align Components with Flexbox

## What you will learn

Flexbox arranges items along one main axis and can align them on the cross axis. It is useful for navigation bars, button groups, and rows of cards.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Set a flex container with `display: flex`, then control direction, alignment, spacing, and wrapping. Use `gap` for predictable separation between items.

## Examples

```css
.toolbar { display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap; }
.toolbar__actions { display: flex; gap: .5rem; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What property adds space between flex items without adding margins to each child?

**Solved answer:** Use `gap` on the flex container.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Set a flex container with `display: flex`, then control direction, alignment, spacing, and wrapping. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Build a header row with a site name and two links that wrap when the screen is narrow.

**One complete solution:**

```css
.site-header { display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap; }
.site-nav { display: flex; gap: 1rem; flex-wrap: wrap; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 021 - Place Elements with CSS Positioning](021-place-elements-with-css-positioning.md) | [Next: Chapter 023 - Arrange Page Regions with CSS Grid](023-arrange-page-regions-with-css-grid.md)

## References

- [MDN: Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox)
