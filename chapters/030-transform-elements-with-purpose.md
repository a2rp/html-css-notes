# Chapter 030 - Transform Elements with Purpose

## What you will learn

Transforms visually move, rotate, scale, or skew an element without changing its place in normal flow.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Transforms are useful for small interaction cues and decorative composition. A transformed element can create a stacking context, so use layering thoughtfully.

## Examples

```css
.tile { transform: rotate(-2deg); }
.tile:hover { transform: translateY(-.25rem) rotate(0); }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Does `transform: translateY()` move later content in normal flow?

**Solved answer:** No. A transform changes visual rendering but keeps the element's original layout space.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Transforms are useful for small interaction cues and decorative composition. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Give a card a subtle hover lift and keep the movement disabled for reduced motion.

**One complete solution:**

```css
.card { transition: transform 160ms ease; }
.card:hover { transform: translateY(-.2rem); }
@media (prefers-reduced-motion: reduce) { .card { transition: none; } .card:hover { transform: none; } }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 029 - Add Clear State Transitions](029-add-clear-state-transitions.md) | [Next: Chapter 031 - Animate Interface Details Carefully](031-animate-interface-details-carefully.md)

## References

- [MDN: CSS transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
