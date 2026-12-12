# Chapter 034 - Create a Small Design System

## What you will learn

A design system is a shared set of tokens, components, and usage rules. Even a small site benefits from consistent color, spacing, type, and interaction patterns.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Start with a few named tokens and a small component set. Document how buttons, cards, headings, and focus states should behave so new pages feel related.

## Examples

```css
:root {
  --color-brand: #174f3a;
  --color-text: #24312a;
  --space-1: .5rem;
  --space-2: 1rem;
  --radius-card: .75rem;
}
.card { padding: var(--space-2); border-radius: var(--radius-card); }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why should a design token have a meaningful name such as `--color-brand`?

**Solved answer:** A role-based name explains where the value is used and lets the actual color change without renaming every component.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Start with a few named tokens and a small component set. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Define three color tokens and two spacing tokens, then use them in a card and button.

**One complete solution:**

```css
:root { --text: #24312a; --brand: #174f3a; --surface: #fff; --space-sm: .5rem; --space-md: 1rem; }
.card { color: var(--text); background: var(--surface); padding: var(--space-md); }
.button { color: white; background: var(--brand); padding: var(--space-sm) var(--space-md); }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 033 - Make Interfaces Accessible to More People](033-make-interfaces-accessible-to-more-people.md) | [Next: Chapter 035 - Keep Pages Fast and Lightweight](035-keep-pages-fast-and-lightweight.md)

## References

- [MDN: CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
