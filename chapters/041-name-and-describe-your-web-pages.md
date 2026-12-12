# Chapter 041 - Name and Describe Your Web Pages

## What you will learn

The document head stores information about a page that is useful to browsers, search previews, and social sharing. This information does not replace clear page content, but it helps software describe and display the page accurately.

## Core idea

Use a unique, concise title, a useful description, a correct character encoding, and a viewport declaration. Social preview metadata can describe a page when it is shared. Keep metadata honest and consistent with the visible page.

## Examples

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Balcony Herb Garden | Green Corner</title>
  <meta name="description" content="A beginner's guide to growing herbs in a small balcony garden.">
</head>
```

The title appears in browser tabs and is often used as a page label. The description summarizes the page for a preview. The viewport declaration allows the layout viewport to match the device width.

```html
<head>
  <meta property="og:title" content="Balcony Herb Garden">
  <meta property="og:description" content="Plan a small, practical herb garden at home.">
  <meta property="og:type" content="article">
</head>
```

These optional social metadata fields provide a title, summary, and content type for a shared preview. Add an image field only when the project has a real, suitable image available.

## Solved exercises

**Question:** Why should two pages in the same site usually have different titles?

**Answer:** A unique title helps people distinguish pages in tabs, bookmarks, history, and previews.

**Exercise:** Write metadata for a page announcing a Saturday community cleanup.

**Solution:**

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Saturday Cleanup | Green Corner</title>
  <meta name="description" content="Join neighbors for a cleanup this Saturday morning.">
</head>
```

## Solved coding challenge

**Challenge:** Add accurate metadata for a page about beginner gardening workshops. Do not promise information that the page does not contain.

**Solution:**

```html
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Beginner Gardening Workshops | Green Corner</title>
  <meta name="description" content="Explore practical gardening workshops for people just getting started.">
  <meta property="og:title" content="Beginner Gardening Workshops">
  <meta property="og:description" content="Find a workshop and learn by growing together.">
  <meta property="og:type" content="website">
</head>
```

## Recap

- Give each page a useful, distinct title and summary.
- Include character encoding and viewport metadata.
- Keep previews accurate and aligned with visible content.

## References

- [MDN: Document metadata](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata)
