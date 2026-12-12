# Chapter 033 - Make Interfaces Accessible to More People

## What you will learn

Accessible pages work with different senses, input methods, and assistive technologies. Semantic structure and keyboard support are essential foundations.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use native controls, labels, meaningful alt text, logical heading order, visible focus, sufficient contrast, and reduced-motion support. Do not communicate status by color alone.

## Examples

```css
:focus-visible { outline: 3px solid #b34b15; outline-offset: 3px; }
```

```html
<label for="search">Search events</label>
<input id="search" name="q" type="search">
<p><span aria-hidden="true">✓</span> Registration is open</p>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why should a keyboard user be able to see which control has focus?

**Solved answer:** A visible focus indicator shows where keyboard actions will apply.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use native controls, labels, meaningful alt text, logical heading order, visible focus, sufficient contrast, and reduced-motion support. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Review a form for label associations, required text, keyboard focus, and a non-color status cue.

**One complete solution:**

```html
<label for="email">Email address (required)</label>
<input id="email" name="email" type="email" required aria-describedby="email-help">
<p id="email-help">We will use this to confirm your registration.</p>
<p><strong>Status:</strong> Registration is open.</p>
```

```css
:focus-visible { outline: 3px solid #b34b15; outline-offset: 3px; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 032 - Apply Visual Effects Without Hiding Content](032-apply-visual-effects-without-hiding-content.md) | [Next: Chapter 034 - Create a Small Design System](034-create-a-small-design-system.md)

## References

- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility)
