# Chapter 009 - Organize Collections and Tabular Data

## What you will learn

Lists represent groups of related items. Tables represent data whose meaning depends on row and column relationships.

By the end of this chapter, you should be able to explain the main idea, recognize when it is useful, and apply it in a small page.

## Core idea

Choose an unordered list when order does not matter, an ordered list for a sequence, and a table for genuinely tabular information. Give tables header cells so relationships are clear.

## Examples

```html
<ul><li>Tomatoes</li><li>Basil</li></ul>
<ol><li>Wash leaves</li><li>Dry gently</li></ol>
<table><tr><th scope="col">Plant</th><th scope="col">Bed</th></tr><tr><td>Basil</td><td>2</td></tr></table>
```

Read each example from the outside in. Identify the document structure first, then trace which CSS selector matches and which declarations change the result. Type the examples into a local page and make one change at a time.

## Common mistakes to avoid

- Choosing an element or selector only for its default appearance.
- Copying a rule without checking what it targets or how it interacts with the cascade.
- Testing only one viewport or only a mouse interaction.
- Adding complexity before a simpler semantic element or layout rule has been tried.

## Check your understanding

**Question:** Would a weekly task sequence be better represented by `ul` or `ol`?

**Solved answer:** Use `ol` because the sequence communicates an order to follow.

## Solved exercise

**Task:** Explain the main idea of this lesson in one sentence and point to the example detail that demonstrates it.

**Solution:** Choose an unordered list when order does not matter, an ordered list for a sequence, and a table for genuinely tabular information. The example demonstrates this through the selectors, elements, and declarations shown above.

## Solved coding challenge

**Challenge:** Create a three-item materials list and a small two-column table of item and quantity.

**One complete solution:**

```html
<h2>Materials</h2><ul><li>Seed tray</li><li>Compost</li><li>Watering can</li></ul>
<table><tr><th scope="col">Item</th><th scope="col">Quantity</th></tr>
<tr><td>Seed tray</td><td>2</td></tr><tr><td>Compost</td><td>1 bag</td></tr></table>
```

Check the result by opening the page at a narrow and a wide viewport, moving through interactive controls with the keyboard, and confirming that the content still makes sense without relying only on color or motion.

## Recap

- Keep structure meaningful and styles focused.
- Prefer small, reusable rules over unexplained overrides.
- Test the finished result with realistic content and more than one way of interacting.

---

[Previous: Chapter 008 - Make Text Content Easy to Scan](008-make-text-content-easy-to-scan.md) | [Next: Chapter 010 - Connect Pages with Helpful Navigation](010-connect-pages-with-helpful-navigation.md)

## References

- [MDN: HTML tables](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
