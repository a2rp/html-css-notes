# Chapter 016 - Follow the Cascade and Inheritance

## What you will learn

The cascade chooses among competing declarations. Some properties inherit from parent elements, while others apply only to the selected element.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Text properties commonly inherit, so setting a body font can establish a site-wide baseline. Box model properties usually do not inherit. Avoid using `!important` as a routine way to resolve conflicts.

## Examples

```css
body { color: #24312a; font-family: system-ui, sans-serif; }
article { padding: 1rem; }
article a { color: #174f3a; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Will a paragraph normally inherit its parent's text color?

**Solved answer:** Yes. Text color is inherited unless a more specific rule gives the paragraph another color.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Text properties commonly inherit, so setting a body font can establish a site-wide baseline. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Set a shared body font and color, then override only the heading color inside a feature section.

**One complete solution:**

```css
body { color: #24312a; font-family: system-ui, sans-serif; }
.feature h2 { color: #174f3a; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 015 - Choose Selectors and Resolve Specificity](015-choose-selectors-and-resolve-specificity.md) | [Next: Chapter 017 - Set Readable Typography](017-set-readable-typography.md)

## References

- [MDN: Cascade, specificity, and inheritance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Cascade_layers)
