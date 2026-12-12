# Chapter 036 - Debug and Test Layouts Systematically

## What you will learn

Debugging means isolating the cause of a problem instead of making random CSS changes. Testing should cover content variations and input methods.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Reproduce the issue, inspect the affected element and computed styles, reduce the problem to a small case, make one change, and retest. Check focus, zoom, narrow screens, and longer content.

## Examples

```css
/* Temporary debugging aid: remove after locating overflow. */
* { outline: 1px solid rgb(220 40 40 / 15%); }
```

```css
/* Robust content track for long text */
.content { min-width: 0; overflow-wrap: anywhere; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why should you change one likely cause at a time while debugging?

**Solved answer:** One change at a time reveals which adjustment fixed or worsened the issue.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Reproduce the issue, inspect the affected element and computed styles, reduce the problem to a small case, make one change, and retest. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** A long URL overflows a card. Add a targeted fix and explain why it helps.

**One complete solution:**

```css
.card__content { min-width: 0; overflow-wrap: anywhere; }
```

The grid or flex child can now shrink below its content's min-content width, and long unbroken text can wrap instead of widening the card.

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 035 - Keep Pages Fast and Lightweight](035-keep-pages-fast-and-lightweight.md) | [Next: Chapter 037 - Use the Right Tools for the Job](037-use-the-right-tools-for-the-job.md)

## References

- [MDN: CSS debugging](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Debugging_CSS)
