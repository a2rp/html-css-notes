# Chapter 019 - Understand the Box Model

## What you will learn

Every element is laid out as a box with content, padding, border, and margin. Box sizing determines how declared dimensions relate to those layers.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

With `content-box`, width applies to content alone. With `border-box`, width includes padding and border, which often makes layouts easier to reason about.

## Examples

```css
* { box-sizing: border-box; }
.card { width: 20rem; padding: 1rem; border: 2px solid #87958b; margin-block: 1rem; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** With `border-box`, does a 20rem width include the padding and border?

**Solved answer:** Yes. The declared width includes content, padding, and border.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** With `content-box`, width applies to content alone. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a card that stays within its parent's width and has comfortable inner spacing.

**One complete solution:**

```css
* { box-sizing: border-box; }
.card { width: min(100%, 32rem); padding: 1.25rem; border: 1px solid #87958b; margin-inline: auto; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 018 - Build Color and Background Systems](018-build-color-and-background-systems.md) | [Next: Chapter 020 - Understand Normal Flow and Layout](020-understand-normal-flow-and-layout.md)

## References

- [MDN: The box model](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)
