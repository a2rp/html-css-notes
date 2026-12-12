# Chapter 014 - Write CSS Rules That Are Easy to Maintain

## What you will learn

CSS rules map selectors to declarations. A consistent stylesheet order and clear class names reduce surprises as a project grows.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Keep selectors focused, group related rules, and use shared classes for repeated patterns. Prefer external stylesheets for site-wide styles and avoid unnecessary inline styling.

## Examples

```css
/* Base */
body { margin: 0; color: #24312a; font-family: system-ui, sans-serif; }
/* Components */
.notice { padding: 1rem; border-radius: .5rem; }
.notice--success { background: #e9f5ee; color: #174f3a; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which is easier to reuse across pages: a class rule or a one-off inline style?

**Solved answer:** A class rule is easier to reuse and update consistently.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Keep selectors focused, group related rules, and use shared classes for repeated patterns. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Make a shared button class with a primary and secondary variation.

**One complete solution:**

```css
.button { display: inline-block; padding: .7rem 1rem; border: 2px solid transparent; border-radius: .4rem; font: inherit; text-decoration: none; }
.button--primary { color: #fff; background: #174f3a; }
.button--secondary { color: #174f3a; background: transparent; border-color: currentColor; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 013 - Build Reusable Page Components](013-build-reusable-page-components.md) | [Next: Chapter 015 - Choose Selectors and Resolve Specificity](015-choose-selectors-and-resolve-specificity.md)

## References

- [MDN: CSS building blocks](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
