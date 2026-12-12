# Chapter 038 - Build a Responsive Landing Page

## What you will learn

A landing page combines a clear message, supporting sections, and a primary action. Good structure and responsive styling keep the goal clear across screens.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Plan a hero, benefits, and call to action. Use semantic sections, descriptive links, a constrained content width, and a flexible card layout. Test the page with real text and keyboard navigation.

## Examples

```html
<main>
  <section class="hero"><h1>Grow together</h1><p>Learn practical gardening in a welcoming community.</p><a class="button" href="#join">Join a workshop</a></section>
  <section id="join"><h2>Upcoming workshops</h2></section>
</main>
```

```css
.hero { width: min(100% - 2rem, 70rem); margin: auto; padding-block: clamp(3rem, 9vw, 7rem); }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What should the primary action link point to in this example?

**Solved answer:** It points to the `join` section because the link's fragment is `#join`.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Plan a hero, benefits, and call to action. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Complete the landing page with three workshop cards, a responsive grid, and a clear sign-up action.

**One complete solution:**

```html
<section id="join" aria-labelledby="workshops-title">
  <h2 id="workshops-title">Upcoming workshops</h2>
  <div class="workshops">
    <article class="card"><h3>Seed starting</h3><p>Saturday, 10 am</p><a href="seed-starting.html">View seed starting workshop</a></article>
    <article class="card"><h3>Healthy soil</h3><p>Sunday, 11 am</p><a href="healthy-soil.html">View healthy soil workshop</a></article>
    <article class="card"><h3>Herb gardens</h3><p>Next Wednesday, 6 pm</p><a href="herb-gardens.html">View herb garden workshop</a></article>
  </div>
</section>
```

```css
.workshops { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); gap: 1rem; }
.card { padding: 1rem; border: 1px solid #cbd5ce; border-radius: .75rem; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 037 - Use the Right Tools for the Job](037-use-the-right-tools-for-the-job.md) | [Next: Chapter 039 - Practice with Solved HTML and CSS Exercises](039-practice-with-solved-html-and-css-exercises.md)

## References

- [MDN: CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
