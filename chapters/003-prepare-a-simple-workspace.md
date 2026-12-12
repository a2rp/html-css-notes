# Chapter 003 - Prepare a Simple Workspace

## What you will learn

A small project needs a predictable place for its page, stylesheet, and optional images. Clear filenames make the relationship between files easy to follow.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Create one project folder, put the main page at its root, and keep styles in a dedicated CSS file. Use relative file paths so the project can move as one unit.

## Examples

```text
garden-page/
  index.html
  styles/
    site.css
  images/
```

```html
<link rel="stylesheet" href="styles/site.css">
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** If the stylesheet is in `styles/site.css`, what relative path should the page use?

**Solved answer:** Use `styles/site.css` when the HTML file is in the project root.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Create one project folder, put the main page at its root, and keep styles in a dedicated CSS file. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add an about page that uses the same stylesheet and link to it from the main page.

**One complete solution:**

```text
garden-page/
  index.html
  about.html
  styles/site.css
```

```html
<!-- Put this same link element in both HTML files. -->
<link rel="stylesheet" href="styles/site.css">
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 002 - Understand the HTML and CSS Partnership](002-understand-the-html-and-css-partnership.md) | [Next: Chapter 004 - Write Your First Complete Web Page](004-write-your-first-complete-web-page.md)

## References

- [MDN: Getting started with the web](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website)
