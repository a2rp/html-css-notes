# Chapter 029 - Add Clear State Transitions

## What you will learn

Transitions animate a property change between states. They can make a hover or focus response feel smoother when motion remains brief and purposeful.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Specify the property, duration, and easing. Provide visible focus styling and respect reduced-motion preferences when transitions are extensive.

## Examples

```css
.button { background: #174f3a; transition: background-color 160ms ease, transform 160ms ease; }
.button:hover { background: #0d3828; transform: translateY(-1px); }
@media (prefers-reduced-motion: reduce) { .button { transition: none; } }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why should a transition name specific properties instead of using `all`?

**Solved answer:** Naming properties avoids animating unrelated changes and makes behavior easier to predict.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Specify the property, duration, and easing. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add a short hover transition and a reduced-motion override to a card link.

**One complete solution:**

```css
.card-link { color: #174f3a; transition: color 150ms ease; }
.card-link:hover { color: #0d3828; }
@media (prefers-reduced-motion: reduce) { .card-link { transition: none; } }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 028 - Use CSS Functions for Flexible Values](028-use-css-functions-for-flexible-values.md) | [Next: Chapter 030 - Transform Elements with Purpose](030-transform-elements-with-purpose.md)

## References

- [MDN: CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
