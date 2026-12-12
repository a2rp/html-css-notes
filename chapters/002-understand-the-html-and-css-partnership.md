# Chapter 002 - Understand the HTML and CSS Partnership

## What you will learn

HTML elements form a document tree. CSS selectors find parts of that tree and declarations assign visual values.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

A browser reads HTML, builds a document structure, then applies CSS rules to matching elements. A selector chooses targets, a property names a setting, and a value supplies the setting.

## Examples

```html
<p class="notice">Your draft was saved.</p>
```

```css
.notice { color: #174f3a; background-color: #e9f5ee; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** In `.notice { color: green; }`, identify the selector, property, and value.

**Solved answer:** `.notice` is the selector, `color` is the property, and `green` is the value.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** A browser reads HTML, builds a document structure, then applies CSS rules to matching elements. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add a warning message beside the notice and give each message a distinct class and visual treatment.

**One complete solution:**

```html
<p class="notice">Your draft was saved.</p>
<p class="warning">A title is still missing.</p>
```

```css
.notice { color: #174f3a; background: #e9f5ee; padding: .75rem; }
.warning { color: #7b351d; background: #fff0e8; padding: .75rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 001 - Shape a Page with HTML and CSS](001-shape-a-page-with-html-and-css.md) | [Next: Chapter 003 - Prepare a Simple Workspace](003-prepare-a-simple-workspace.md)

## References

- [MDN: CSS first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
