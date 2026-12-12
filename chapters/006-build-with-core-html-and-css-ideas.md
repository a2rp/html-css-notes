# Chapter 006 - Build with Core HTML and CSS Ideas

## What you will learn

Reusable elements and rules make pages consistent. Begin with simple structure, readable selectors, and a small set of deliberate styles.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use semantic elements for purpose, classes for reusable styling, and shared CSS rules for repeated patterns. Avoid adding a class when an existing semantic element already expresses the needed meaning.

## Examples

```html
<section class="feature">
  <h2>Fresh from the garden</h2>
  <p>Pick up herbs every Saturday morning.</p>
</section>
```

```css
.feature { padding: 1rem; border-left: .25rem solid #32825b; }
.feature p { line-height: 1.6; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What does the `feature` class help the stylesheet identify?

**Solved answer:** It identifies this section as a reusable feature component that can receive shared styling.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use semantic elements for purpose, classes for reusable styling, and shared CSS rules for repeated patterns. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a reusable `.panel` style and use it on two separate content sections.

**One complete solution:**

```html
<section class="panel"><h2>Opening hours</h2><p>Saturday, 9 am to noon.</p></section>
<section class="panel"><h2>Location</h2><p>By the community greenhouse.</p></section>
```

```css
.panel { padding: 1rem; margin-block: 1rem; border: 1px solid #ccd5cf; border-radius: .5rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 005 - Use a Reliable Page-Building Workflow](005-use-a-reliable-page-building-workflow.md) | [Next: Chapter 007 - Give Every Document a Clear Structure](007-give-every-document-a-clear-structure.md)

## References

- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
