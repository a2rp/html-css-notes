# Chapter 001 - Shape a Page with HTML and CSS

## What you will learn

A web page combines meaningful content with visual presentation. HTML describes the content and its relationships. CSS controls how that content looks and adapts to different screens.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

HTML gives a page structure; CSS gives that structure a visual system. Keep content in HTML and presentation in stylesheets so each remains easier to understand and change.

## Examples

```html
<main class="card">
  <h1>Garden Journal</h1>
  <p>Small notes from the backyard.</p>
  <a href="journal.html">Read the journal</a>
</main>
```

```css
.card { max-width: 36rem; margin: 2rem auto; padding: 1.5rem; }
.card h1 { color: #174f3a; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which language should contain a heading, and which should set its color?

**Solved answer:** The heading belongs in HTML because it is content. CSS should set its color because that is presentation.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** HTML gives a page structure; CSS gives that structure a visual system. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Build a compact profile card with a heading, description, and link, then style its width, spacing, and heading color.

**One complete solution:**

```html
<article class="profile">
  <h2>Mira Sen</h2>
  <p>Learning to grow herbs on a balcony.</p>
  <a href="profile.html">View profile</a>
</article>
```

```css
.profile { max-width: 28rem; padding: 1.25rem; margin: 2rem auto; border: 1px solid #ccd5cf; border-radius: .75rem; }
.profile h2 { color: #174f3a; }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Next: Chapter 002 - Understand the HTML and CSS Partnership](002-understand-the-html-and-css-partnership.md)

## References

- [MDN: HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
