# Chapter 013 - Build Reusable Page Components

## What you will learn

A component is a repeated interface pattern with a clear purpose, such as a card, alert, navigation bar, or button.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Keep component markup consistent and style it through a small class API. Use semantic HTML first, then add classes for visual variants and state.

## Examples

```html
<article class="event-card">
  <p class="event-card__date">Saturday, 10 am</p>
  <h2 class="event-card__title">Seed swap</h2>
  <a class="button" href="event.html">View event</a>
</article>
```

```css
.event-card { padding: 1rem; border: 1px solid #cbd5ce; border-radius: .75rem; }
.event-card__date { color: #52645a; }
.button { display: inline-block; padding: .65rem 1rem; background: #174f3a; color: white; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why might repeated event cards share the same class names?

**Solved answer:** Shared classes let one consistent rule style all cards and make maintenance easier.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Keep component markup consistent and style it through a small class API. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create two event cards that share structure but use a modifier class for a featured event.

**One complete solution:**

```html
<article class="event-card"><h2>Seed swap</h2><p>Saturday at 10 am.</p></article>
<article class="event-card event-card--featured"><h2>Garden tour</h2><p>Sunday at 11 am.</p></article>
```

```css
.event-card { padding: 1rem; border: 1px solid #cbd5ce; }
.event-card--featured { border-color: #174f3a; background: #e9f5ee; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 012 - Create Forms People Can Complete](012-create-forms-people-can-complete.md) | [Next: Chapter 014 - Write CSS Rules That Are Easy to Maintain](014-write-css-rules-that-are-easy-to-maintain.md)

## References

- [MDN: HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
