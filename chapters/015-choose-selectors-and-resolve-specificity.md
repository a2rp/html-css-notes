# Chapter 015 - Choose Selectors and Resolve Specificity

## What you will learn

Selectors target elements. When rules conflict, the cascade considers origin, importance, specificity, and source order.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

A type selector targets an element name, a class selector targets a reusable class, and an ID selector targets one unique element. Keep specificity low so later component styles remain predictable.

## Examples

```css
/* Type selector */
button { font: inherit; }
/* Class selector */
.button { padding: .7rem 1rem; }
/* Combining selectors increases specificity */
nav .button { color: white; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which selector is more specific: `p` or `.summary`?

**Solved answer:** `.summary` is more specific because a class selector outranks a type selector.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** A type selector targets an element name, a class selector targets a reusable class, and an ID selector targets one unique element. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Style all links, then give a `.button-link` a distinct appearance without using an ID selector.

**One complete solution:**

```css
a { color: #174f3a; }
.button-link { display: inline-block; padding: .65rem 1rem; color: white; background: #174f3a; border-radius: .4rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 014 - Write CSS Rules That Are Easy to Maintain](014-write-css-rules-that-are-easy-to-maintain.md) | [Next: Chapter 016 - Follow the Cascade and Inheritance](016-follow-the-cascade-and-inheritance.md)

## References

- [MDN: CSS selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_selectors)
