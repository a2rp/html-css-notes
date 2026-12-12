# Chapter 012 - Create Forms People Can Complete

## What you will learn

Forms collect information through controls. A visible label should identify each field, and native constraints can catch simple input mistakes.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Pair every form control with a label. Choose the appropriate input type, mark required fields, and explain errors in text. Client-side validation improves feedback but does not replace server-side checks.

## Examples

```html
<form action="/signup" method="post">
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" required>
  <button type="submit">Join the list</button>
</form>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What connects the visible label to the email field?

**Solved answer:** The label's `for="email"` value matches the input's `id="email"`.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Pair every form control with a label. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Make a feedback form with a required name, email, and message field, plus a submit button.

**One complete solution:**

```html
<form action="/feedback" method="post">
  <label for="name">Name</label><input id="name" name="name" autocomplete="name" required>
  <label for="email">Email</label><input id="email" name="email" type="email" autocomplete="email" required>
  <label for="message">Message</label><textarea id="message" name="message" rows="5" required></textarea>
  <button type="submit">Send feedback</button>
</form>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 011 - Present Images and Media with Context](011-present-images-and-media-with-context.md) | [Next: Chapter 013 - Build Reusable Page Components](013-build-reusable-page-components.md)

## References

- [MDN: Your first form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form)
