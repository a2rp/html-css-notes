# Chapter 011 - Present Images and Media with Context

## What you will learn

Images can carry information or decorate a page. Alternative text should express an informative image's purpose, while decorative images can use empty alternative text.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use `alt` text that conveys the useful information rather than repeating nearby captions. Add width and height when known to reserve layout space. Provide captions when context or credit is useful.

## Examples

```html
<figure>
  <img src="images/seedlings.jpg" alt="Three tomato seedlings with their first leaves" width="640" height="420">
  <figcaption>Seedlings ready for larger pots.</figcaption>
</figure>
<img src="images/leaf-divider.svg" alt="">
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** What should the alt text be for a decorative divider that adds no information?

**Solved answer:** Use empty alt text, `alt=""`, so assistive technology can skip it.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use `alt` text that conveys the useful information rather than repeating nearby captions. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add an informative image with dimensions and a caption, then add a decorative image with empty alt text.

**One complete solution:**

```html
<figure><img src="images/compost-bin.jpg" alt="A lidded compost bin beside the garden shed" width="600" height="400"><figcaption>Compost is turned weekly.</figcaption></figure>
<img src="images/flower-divider.svg" alt="">
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 010 - Connect Pages with Helpful Navigation](010-connect-pages-with-helpful-navigation.md) | [Next: Chapter 012 - Create Forms People Can Complete](012-create-forms-people-can-complete.md)

## References

- [MDN: Images in HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_images)
