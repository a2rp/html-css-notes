# Chapter 010 - Connect Pages with Helpful Navigation

## What you will learn

Links connect related pages and locations. Descriptive link text lets people understand the destination before activating it.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Use anchors with a meaningful `href`. Relative paths work well for pages in the same project. Use in-page fragment links when a long document needs a table of contents.

## Examples

```html
<nav aria-label="Main navigation">
  <a href="index.html">Home</a>
  <a href="events.html">Community events</a>
</nav>
<a href="#schedule">Jump to the schedule</a>
<section id="schedule"><h2>Schedule</h2></section>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Why is 'Read more' less useful than 'Read the community event schedule'?

**Solved answer:** The second link states its destination, even when read without surrounding text.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Use anchors with a meaningful `href`. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Add a three-link navigation and a page bookmark to a section named `contact`.

**One complete solution:**

```html
<nav aria-label="Main navigation"><a href="index.html">Home</a> <a href="events.html">Events</a> <a href="about.html">About us</a></nav>
<a href="#contact">Go to contact details</a>
<section id="contact"><h2>Contact details</h2><p>Visit the welcome desk.</p></section>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 009 - Organize Collections and Tabular Data](009-organize-collections-and-tabular-data.md) | [Next: Chapter 011 - Present Images and Media with Context](011-present-images-and-media-with-context.md)

## References

- [MDN: Creating links](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
