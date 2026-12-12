# Chapter 031 - Animate Interface Details Carefully

## What you will learn

Keyframe animations describe multiple visual states over time. Animation can guide attention, but constant or large movement can distract and create discomfort.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use animation sparingly, keep durations short, and provide a reduced-motion alternative. Avoid animating layout-heavy properties when a transform or opacity can achieve the same result.

## Examples

```css
@keyframes arrive { from { opacity: 0; transform: translateY(.5rem); } to { opacity: 1; transform: none; } }
.notice { animation: arrive 220ms ease-out both; }
@media (prefers-reduced-motion: reduce) { .notice { animation: none; } }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Which is usually less disruptive to layout: animating opacity or height?

**Solved answer:** Animating opacity usually does not cause surrounding content to reflow, unlike changing height.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use animation sparingly, keep durations short, and provide a reduced-motion alternative. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Animate a notification's entrance with opacity and transform, and turn it off for reduced motion.

**One complete solution:**

```css
@keyframes enter { from { opacity: 0; transform: translateY(.5rem); } to { opacity: 1; transform: translateY(0); } }
.toast { animation: enter 180ms ease-out both; }
@media (prefers-reduced-motion: reduce) { .toast { animation: none; } }
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 030 - Transform Elements with Purpose](030-transform-elements-with-purpose.md) | [Next: Chapter 032 - Apply Visual Effects Without Hiding Content](032-apply-visual-effects-without-hiding-content.md)

## References

- [MDN: CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)
