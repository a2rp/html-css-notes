# Chapter 004 - Write Your First Complete Web Page

## What you will learn

A complete page starts with a doctype, a root element, document metadata, and visible page content.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

The doctype tells the browser to use modern HTML parsing. The head stores metadata and stylesheet connections. The body contains content people see and use.

## Examples

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Garden Journal</title>
  </head>
  <body><h1>Garden Journal</h1></body>
</html>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Where should the page title appear: in the head or the body?

**Solved answer:** The `<title>` belongs in the head. It names the document in browser and history interfaces.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** The doctype tells the browser to use modern HTML parsing. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a page for a neighborhood book swap with a title, main heading, and introductory paragraph.

**One complete solution:**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Neighborhood Book Swap</title>
  </head>
  <body>
    <main><h1>Neighborhood Book Swap</h1><p>Share a story and discover another.</p></main>
  </body>
</html>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 003 - Prepare a Simple Workspace](003-prepare-a-simple-workspace.md) | [Next: Chapter 005 - Use a Reliable Page-Building Workflow](005-use-a-reliable-page-building-workflow.md)

## References

- [MDN: Your first website](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website)
