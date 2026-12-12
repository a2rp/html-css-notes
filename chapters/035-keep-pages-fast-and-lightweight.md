# Chapter 035 - Keep Pages Fast and Lightweight

## What you will learn

Performance affects how quickly a page becomes useful. Efficient assets, restrained CSS, and stable layouts help pages feel responsive.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use appropriately sized images, specify dimensions, avoid unnecessary effects, and remove unused styles. Prioritize the content needed for the initial view and test under slower conditions.

## Examples

```html
<img src="images/garden-640.jpg" alt="Seedlings in a tray" width="640" height="420" loading="lazy">
```

```css
img, video { max-width: 100%; height: auto; }
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why include image width and height attributes?

**Solved answer:** They let the browser reserve space and reduce layout shifts while the image loads.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use appropriately sized images, specify dimensions, avoid unnecessary effects, and remove unused styles. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Improve a page with a below-the-fold image by adding dimensions and lazy loading.

**One complete solution:**

```html
<img src="images/community-bed-800.jpg" alt="Raised beds ready for planting" width="800" height="533" loading="lazy">
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 034 - Create a Small Design System](034-create-a-small-design-system.md) | [Next: Chapter 036 - Debug and Test Layouts Systematically](036-debug-and-test-layouts-systematically.md)

## References

- [web.dev: Fast load times](https://web.dev/fast/)
