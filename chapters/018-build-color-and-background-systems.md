# Chapter 018 - Build Color and Background Systems

## What you will learn

Color gives interface elements meaning and creates visual grouping. Text, surfaces, borders, and focus indicators need enough contrast to remain perceivable.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Choose a compact palette with roles such as text, surface, accent, and border. Test foreground and background combinations together. Background images should not carry essential information alone.

## Examples

```css
:root { --ink: #24312a; --surface: #fff; --accent: #174f3a; --soft: #e9f5ee; }
body { color: var(--ink); background: var(--surface); }
.callout { color: var(--accent); background: var(--soft); }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why define an accent color as a custom property?

**Solved answer:** A named value can be reused and adjusted consistently across the stylesheet.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Choose a compact palette with roles such as text, surface, accent, and border. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Define page background, text, accent, and border colors as variables and apply them to a card.

**One complete solution:**

```css
:root { --page: #f7f8f6; --ink: #25312a; --accent: #174f3a; --line: #cbd5ce; }
body { color: var(--ink); background: var(--page); }
.card { border: 1px solid var(--line); }
.card a { color: var(--accent); }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 017 - Set Readable Typography](017-set-readable-typography.md) | [Next: Chapter 019 - Understand the Box Model](019-understand-the-box-model.md)

## References

- [MDN: CSS colors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors)
