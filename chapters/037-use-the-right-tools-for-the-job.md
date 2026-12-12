# Chapter 037 - Use the Right Tools for the Job

## What you will learn

A practical front-end workflow uses a text editor, browser developer tools, version control, and optional build tooling when a project benefits from it.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Begin with plain HTML and CSS for small pages. Add a formatter, validator, preprocessor, or bundler only when it solves a real project need. Keep source files understandable and avoid committing generated clutter.

## Examples

```text
project/
  index.html
  styles.css
  assets/
  .gitignore
```

```gitignore
.DS_Store
node_modules/
dist/
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Should every small static page require a complex build tool?

**Solved answer:** No. Use the simplest workflow that meets the project's needs.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Begin with plain HTML and CSS for small pages. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Organize a small static project and ignore generated output and installed dependencies.

**One complete solution:**

```text
site/
  index.html
  styles/site.css
  assets/images/
  .gitignore
```

```gitignore
node_modules/
dist/
*.log
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 036 - Debug and Test Layouts Systematically](036-debug-and-test-layouts-systematically.md) | [Next: Chapter 038 - Build a Responsive Landing Page](038-build-a-responsive-landing-page.md)

## References

- [MDN: Web development tools](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Tools_and_setup)
