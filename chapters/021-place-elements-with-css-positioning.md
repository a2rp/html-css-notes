# Chapter 021 - Place Elements with CSS Positioning

## What you will learn

Positioning changes where an element is placed relative to normal flow, its containing block, or the viewport.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use `position: relative` to establish a reference for a positioned child. Use sticky or fixed positioning only when it improves navigation without covering content. Include sensible stacking order when layers overlap.

## Examples

```css
.card { position: relative; padding: 1rem; }
.card__badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which positioned ancestor can define the containing block for an absolute badge?

**Solved answer:** A positioned ancestor such as `.card { position: relative; }` can define that containing block.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use `position: relative` to establish a reference for a positioned child. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Place a small 'New' badge at the top-right of a card without taking it out of the card's bounds.

**One complete solution:**

```css
.card { position: relative; padding: 1.5rem; border: 1px solid #cbd5ce; }
.badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; padding: .2rem .5rem; background: #e9f5ee; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 020 - Understand Normal Flow and Layout](020-understand-normal-flow-and-layout.md) | [Next: Chapter 022 - Align Components with Flexbox](022-align-components-with-flexbox.md)

## References

- [MDN: Positioning](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Positioning)
