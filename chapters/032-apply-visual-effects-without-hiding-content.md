# Chapter 032 - Apply Visual Effects Without Hiding Content

## What you will learn

Shadows, filters, gradients, and rounded corners can communicate depth and grouping. Effects should support hierarchy rather than compete with content.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use restrained shadows and clear borders. Ensure text remains legible over backgrounds and keep focus indicators visible even when an element has a custom shape or shadow.

## Examples

```css
.panel { border: 1px solid #d4ddd6; border-radius: .75rem; box-shadow: 0 .5rem 1.5rem rgb(20 40 28 / 10%); }
.hero { background: linear-gradient(120deg, #174f3a, #32825b); color: white; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What can help define a panel if its shadow is not visible?

**Solved answer:** A border, surface contrast, and spacing can preserve the panel boundary.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use restrained shadows and clear borders. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Style a raised card with a subtle shadow and a visible border for clarity.

**One complete solution:**

```css
.raised-card { border: 1px solid #cbd5ce; border-radius: .75rem; background: white; box-shadow: 0 .5rem 1.25rem rgb(20 40 28 / 10%); }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 031 - Animate Interface Details Carefully](031-animate-interface-details-carefully.md) | [Next: Chapter 033 - Make Interfaces Accessible to More People](033-make-interfaces-accessible-to-more-people.md)

## References

- [MDN: CSS filters](https://developer.mozilla.org/en-US/docs/Web/CSS/filter)
