# Chapter 052 - Use Progressive Enhancement and Fallbacks

## What you will learn

Progressive enhancement starts with content and behavior that work reliably, then adds richer styling when the browser supports it. Fallbacks help a page remain understandable when a feature or asset is unavailable.

## Core idea

Use semantic HTML as the foundation. Add CSS features in layers and use feature queries when a newer layout needs a fallback. Test the experiences that matter to the audience instead of assuming every browser behaves identically.

## Examples

```css
/* A simple fallback layout */
.cards { display: flex; flex-wrap: wrap; gap: 1rem; }
.cards > * { flex: 1 1 16rem; }

/* A grid layout where supported */
@supports (display: grid) {
  .cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); }
}
```

The flex layout remains a usable fallback. The feature query applies the grid version only when the browser understands the tested declaration.

```html
<video controls>
  <source src="media/demo.mp4" type="video/mp4">
  <p>Video is unavailable. <a href="demo-transcript.html">Read the transcript</a>.</p>
</video>
```

The page still communicates the next step when video playback is unavailable. Essential instructions should not exist only inside an unsupported visual effect or media file.

## Solved exercises

**Question:** What should remain usable when an optional CSS effect is unsupported?

**Answer:** The content, structure, and essential task should remain understandable and usable.

**Exercise:** Add a plain color fallback before a gradient background.

**Solution:**

```css
.hero { background-color: #174f3a; background-image: linear-gradient(120deg, #174f3a, #32825b); }
```

## Solved coding challenge

**Challenge:** Create a feature card that uses a basic layout first, upgrades to grid where supported, and keeps a readable fallback surface color.

**Solution:**

```css
.feature-list { display: flex; flex-wrap: wrap; gap: 1rem; }
.feature-card { flex: 1 1 16rem; padding: 1rem; background-color: #f2f6f3; }
@supports (display: grid) {
  .feature-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr)); }
}
```

## Recap

- Build a meaningful HTML foundation before adding visual enhancements.
- Provide a usable fallback for optional layout and media features.
- Test the browser and input combinations your audience needs to use.

## References

- [MDN: Progressive enhancement](https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement)
