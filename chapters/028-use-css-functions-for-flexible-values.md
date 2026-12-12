# Chapter 028 - Use CSS Functions for Flexible Values

## What you will learn

CSS functions calculate or transform values. Functions such as `calc()`, `min()`, `max()`, `clamp()`, and `var()` help create flexible rules.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use `calc()` for arithmetic across compatible units and `clamp()` for a value with a minimum, preferred, and maximum. Keep the result understandable by choosing meaningful bounds.

## Examples

```css
.page { padding-inline: max(1rem, calc((100vw - 72rem) / 2)); }
h1 { font-size: clamp(2rem, 5vw, 4rem); }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What do the three values in `clamp(2rem, 5vw, 4rem)` represent?

**Solved answer:** They are the minimum, preferred, and maximum size.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use `calc()` for arithmetic across compatible units and `clamp()` for a value with a minimum, preferred, and maximum. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Use a bounded heading size and a page gutter that grows on wide screens.

**One complete solution:**

```css
h1 { font-size: clamp(2rem, 4vw + 1rem, 4.5rem); }
.page { padding-inline: max(1rem, calc((100vw - 70rem) / 2)); }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 027 - Reuse Values with CSS Custom Properties](027-reuse-values-with-css-custom-properties.md) | [Next: Chapter 029 - Add Clear State Transitions](029-add-clear-state-transitions.md)

## References

- [MDN: CSS values and units](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
