# Chapter 007 - Give Every Document a Clear Structure

## What you will learn

Landmark and section elements describe the role of page regions. A logical heading order helps readers understand how ideas are grouped.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use `header`, `nav`, `main`, `section`, `article`, and `footer` when they describe the content's role. Keep one clear main region and use headings in a meaningful hierarchy.

## Examples

```html
<header><p>Northside Library</p></header>
<main>
  <article><h1>Reading Circle</h1><p>Meet every Thursday.</p></article>
</main>
<footer><p>Community programs</p></footer>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which element should wrap the page's primary unique content?

**Solved answer:** Use `<main>` for the primary content of that page.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use `header`, `nav`, `main`, `section`, `article`, and `footer` when they describe the content's role. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add a navigation region with two links and a section for upcoming events.

**One complete solution:**

```html
<header><p>Northside Library</p>
  <nav aria-label="Main navigation"><a href="index.html">Home</a> <a href="events.html">Events</a></nav>
</header>
<main><section aria-labelledby="upcoming"><h1 id="upcoming">Upcoming events</h1><p>Reading Circle meets Thursday.</p></section></main>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 006 - Build with Core HTML and CSS Ideas](006-build-with-core-html-and-css-ideas.md) | [Next: Chapter 008 - Make Text Content Easy to Scan](008-make-text-content-easy-to-scan.md)

## References

- [MDN: Document and website structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents)
