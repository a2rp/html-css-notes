# Chapter 017 - Set Readable Typography

## What you will learn

Typography controls the readability and hierarchy of text. Font family, size, weight, line height, and measure all affect how comfortably people read.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use a readable base size, a generous line height, and a limited line length for long text. Keep heading sizes visibly hierarchical and preserve sufficient contrast.

## Examples

```css
body { font: 1rem/1.6 system-ui, sans-serif; }
.article-copy { max-width: 68ch; }
h1 { font-size: clamp(2rem, 5vw, 3.5rem); line-height: 1.1; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What does the `68ch` maximum width help control?

**Solved answer:** It limits the text measure to a comfortable number of characters per line.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use a readable base size, a generous line height, and a limited line length for long text. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Style body copy and three heading levels with clear size and line-height differences.

**One complete solution:**

```css
body { font: 1rem/1.65 system-ui, sans-serif; }
h1 { font-size: 2.5rem; line-height: 1.1; }
h2 { font-size: 1.75rem; line-height: 1.2; }
h3 { font-size: 1.25rem; line-height: 1.3; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 016 - Follow the Cascade and Inheritance](016-follow-the-cascade-and-inheritance.md) | [Next: Chapter 018 - Build Color and Background Systems](018-build-color-and-background-systems.md)

## References

- [MDN: Styling text](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling)
