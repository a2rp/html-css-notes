# Chapter 040 - Check Your Understanding with a Solved Quiz

## What you will learn

A self-check can reveal which concepts need another pass. Explain why an answer is correct rather than memorizing isolated terms.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Review structure, selectors, the cascade, layout, responsiveness, forms, and accessibility. For each question, trace the relevant rule or semantic relationship.

## Examples

```css
.notice { color: #174f3a; }
main .notice { color: #24312a; }
```

For a paragraph with class `notice` inside `main`, the second selector is more specific and its color wins when both rules apply at the same origin and importance.

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which declaration wins for `.notice` inside `main` in this example?

**Solved answer:** `main .notice` wins because it has greater specificity than `.notice`.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Review structure, selectors, the cascade, layout, responsiveness, forms, and accessibility. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Answer a mini review on semantic HTML, the box model, responsive layout, form labels, and focus indicators.

**One complete solution:**

```text
1. What element holds the page's primary content? <main>
2. What does border-box include in its declared width? Content, padding, and border.
3. Which CSS layout is suited to two-dimensional rows and columns? Grid.
4. How is a form label associated with an input? Matching for and id values.
5. What helps keyboard users locate the active control? A visible focus indicator.
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 039 - Practice with Solved HTML and CSS Exercises](039-practice-with-solved-html-and-css-exercises.md)

## References

- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development)
