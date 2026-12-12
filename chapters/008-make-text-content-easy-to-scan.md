# Chapter 008 - Make Text Content Easy to Scan

## What you will learn

Headings, paragraphs, quotations, and emphasis communicate the shape and importance of text.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use headings to introduce sections, paragraphs for prose, and emphasis only when it changes meaning. Do not choose a heading level only because its default font size looks convenient.

## Examples

```html
<article>
  <h1>Choosing seeds</h1>
  <p>Start with plants suited to your <strong>local climate</strong>.</p>
  <blockquote><p>Healthy soil supports healthy roots.</p></blockquote>
</article>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Should a heading level be selected for visual size or document structure?

**Solved answer:** Choose the heading level for document structure, then style its size with CSS.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use headings to introduce sections, paragraphs for prose, and emphasis only when it changes meaning. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Write a short article with a title, two section headings, and one emphasized safety note.

**One complete solution:**

```html
<article>
  <h1>Safe tool storage</h1>
  <h2>After each use</h2><p>Clean and dry garden tools.</p>
  <h2>Before storing</h2><p><strong>Keep sharp edges covered.</strong></p>
</article>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 007 - Give Every Document a Clear Structure](007-give-every-document-a-clear-structure.md) | [Next: Chapter 009 - Organize Collections and Tabular Data](009-organize-collections-and-tabular-data.md)

## References

- [MDN: HTML text fundamentals](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Headings_and_paragraphs)
