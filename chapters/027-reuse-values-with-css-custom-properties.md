# Chapter 027 - Reuse Values with CSS Custom Properties

## What you will learn

Custom properties store reusable values in the cascade. They can represent colors, spacing, borders, and other design tokens.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Define global values on `:root` and override them on a component or theme when needed. Custom properties are evaluated by the browser and can respond to inheritance and cascade rules.

## Examples

```css
:root { --space: 1rem; --brand: #174f3a; }
.card { padding: var(--space); border-color: var(--brand); }
.card--compact { --space: .5rem; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** How does `.card--compact` change the padding without duplicating the card rule?

**Solved answer:** It overrides the inherited `--space` custom property with a smaller value.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Define global values on `:root` and override them on a component or theme when needed. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create color and spacing tokens and use a compact modifier to reduce spacing in one card.

**One complete solution:**

```css
:root { --space-card: 1.25rem; --brand: #174f3a; }
.card { padding: var(--space-card); border: 1px solid var(--brand); }
.card--compact { --space-card: .65rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 026 - Design Responsive Components](026-design-responsive-components.md) | [Next: Chapter 028 - Use CSS Functions for Flexible Values](028-use-css-functions-for-flexible-values.md)

## References

- [MDN: CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
