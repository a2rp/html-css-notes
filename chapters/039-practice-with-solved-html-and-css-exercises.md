# Chapter 039 - Practice with Solved HTML and CSS Exercises

## What you will learn

Practice turns concepts into skills. Each task should have a clear goal, a small scope, and a way to inspect whether the result works.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Read the requirement, identify the relevant HTML or CSS concept, implement one small change, and test the result. Compare the solution with your own approach and explain the tradeoff.

## Examples

```html
<p class="status status--open">Applications are open</p>
```

```css
.status { padding: .75rem; border-radius: .4rem; }
.status--open { color: #174f3a; background: #e9f5ee; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which class carries the reusable base style and which class selects the open status variant?

**Solved answer:** `.status` is the reusable base class and `.status--open` is the variant class.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Read the requirement, identify the relevant HTML or CSS concept, implement one small change, and test the result. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Write and solve a small exercise that combines semantic HTML, a reusable class, and keyboard-friendly focus styling.

**One complete solution:**

```html
<a class="action-link" href="signup.html">Sign up for a workshop</a>
```

```css
.action-link { display: inline-block; padding: .7rem 1rem; color: white; background: #174f3a; border-radius: .4rem; }
.action-link:focus-visible { outline: 3px solid #b34b15; outline-offset: 3px; }
```

The link has a descriptive destination, reusable class styling, and a visible keyboard focus indicator.

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 038 - Build a Responsive Landing Page](038-build-a-responsive-landing-page.md) | [Next: Chapter 040 - Check Your Understanding with a Solved Quiz](040-check-your-understanding-with-a-solved-quiz.md)

## References

- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
