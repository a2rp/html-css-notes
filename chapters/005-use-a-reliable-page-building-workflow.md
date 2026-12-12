# Chapter 005 - Use a Reliable Page-Building Workflow

## What you will learn

A steady workflow separates content, structure, styling, and review into small steps.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Start with the user's goal, outline the content, write semantic HTML, add CSS in layers, then inspect keyboard use and narrow screens. Small changes are easier to diagnose than a large untested rewrite.

## Examples

```text
1. Write the page outline.
2. Add semantic HTML.
3. Connect the stylesheet.
4. Style one section at a time.
5. Check keyboard and viewport behavior.
```

```css
/* Establish shared defaults before component details. */
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why is it helpful to inspect the page after styling one section?

**Solved answer:** A small review makes it easier to identify which recent change caused a layout or readability problem.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Start with the user's goal, outline the content, write semantic HTML, add CSS in layers, then inspect keyboard use and narrow screens. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Plan a three-step workflow for adding a contact form and include a check for keyboard access.

**One complete solution:**

```text
1. Outline the form and label each field in HTML.
2. Add spacing, focus styles, and a clear submit button in CSS.
3. Tab through every field, submit with the keyboard, and check a narrow screen.
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 004 - Write Your First Complete Web Page](004-write-your-first-complete-web-page.md) | [Next: Chapter 006 - Build with Core HTML and CSS Ideas](006-build-with-core-html-and-css-ideas.md)

## References

- [MDN: Getting started with the web](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website)
