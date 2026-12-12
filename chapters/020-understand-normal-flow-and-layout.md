# Chapter 020 - Understand Normal Flow and Layout

## What you will learn

Normal flow places block elements in document order and lets inline content wrap within available space. Layout tools can then arrange content for a specific design.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Start with normal flow because it naturally adapts to varying content. Add flexbox or grid when the relationship among items needs alignment or columns.

## Examples

```html
<main>
  <h1>Community garden</h1>
  <p>New members are welcome.</p>
  <section><h2>Next gathering</h2><p>Saturday morning.</p></section>
</main>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why is normal flow a helpful starting point for a page?

**Solved answer:** It follows document order and adapts naturally as content grows or the viewport narrows.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Start with normal flow because it naturally adapts to varying content. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add a readable centered content column while preserving normal flow for paragraphs.

**One complete solution:**

```css
main { width: min(100% - 2rem, 70rem); margin-inline: auto; }
article { max-width: 68ch; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 019 - Understand the Box Model](019-understand-the-box-model.md) | [Next: Chapter 021 - Place Elements with CSS Positioning](021-place-elements-with-css-positioning.md)

## References

- [MDN: Introduction to CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Introduction)
