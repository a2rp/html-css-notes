# Chapter 025 - Make Pages Responsive

## What you will learn

Responsive design lets content adapt to different viewport sizes and input methods. Flexible widths, wrapping, and media queries work together.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Start with a page that works in a narrow viewport. Add breakpoints only when the content needs a layout change, not to target particular devices.

## Examples

```css
.container { width: min(100% - 2rem, 72rem); margin-inline: auto; }
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(15rem, 1fr)); gap: 1rem; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Should a breakpoint be chosen by a device model or by when the content needs more room?

**Solved answer:** Choose it when the content and layout need more room.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Start with a page that works in a narrow viewport. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Make a two-column article layout collapse to one column when the viewport is too narrow.

**One complete solution:**

```css
.article-layout { display: grid; grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr); gap: 2rem; }
@media (max-width: 50rem) { .article-layout { grid-template-columns: 1fr; } }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 024 - Choose Reliable Layout Patterns](024-choose-reliable-layout-patterns.md) | [Next: Chapter 026 - Design Responsive Components](026-design-responsive-components.md)

## References

- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
