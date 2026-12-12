# Chapter 044 - Serve the Right Image for Each Screen

## What you will learn

Responsive images let a browser choose an image file and crop that suit the display and layout. This can improve sharpness, art direction, and loading time.

## Core idea

Use `srcset` with width descriptors and `sizes` when the same image is available at multiple resolutions. Use `picture` with `source` elements when a different crop or format is appropriate at a breakpoint. Keep a useful `alt` description on the fallback `img`.

## Examples

```html
<img
  src="images/seedlings-800.jpg"
  srcset="images/seedlings-400.jpg 400w, images/seedlings-800.jpg 800w, images/seedlings-1200.jpg 1200w"
  sizes="(max-width: 40rem) 100vw, 50vw"
  width="1200"
  height="800"
  alt="Rows of young seedlings in a greenhouse">
```

The width descriptors tell the browser the intrinsic width of each file. The `sizes` value estimates how wide the image will appear in the layout, helping the browser select an appropriate candidate.

```html
<picture>
  <source media="(max-width: 35rem)" srcset="images/garden-portrait.jpg">
  <source media="(min-width: 35.01rem)" srcset="images/garden-wide.jpg">
  <img src="images/garden-wide.jpg" width="1200" height="700" alt="A community garden with raised beds">
</picture>
```

Use `picture` for art direction, such as a crop that keeps the important subject visible on a narrow screen. The inner `img` remains the fallback and carries the alternative text.

## Solved exercises

**Question:** What is the difference between using `srcset` and using `picture` with a media condition?

**Answer:** `srcset` commonly gives the browser several resolutions of the same image to choose from. `picture` can select a different image or crop under a condition.

**Exercise:** Add a small and large candidate for a profile image that is displayed at the full viewport width on narrow screens and half width on larger screens.

**Solution:**

```html
<img src="images/profile-800.jpg"
  srcset="images/profile-400.jpg 400w, images/profile-800.jpg 800w"
  sizes="(max-width: 40rem) 100vw, 50vw"
  width="800" height="800" alt="Garden volunteer holding a seedling">
```

## Solved coding challenge

**Challenge:** Create an informative responsive image with three width candidates, correct dimensions, and descriptive alternative text. Add a narrow-screen crop using `picture`.

**Solution:**

```html
<picture>
  <source media="(max-width: 34rem)" srcset="images/raised-bed-tall.jpg">
  <img src="images/raised-bed-800.jpg"
    srcset="images/raised-bed-400.jpg 400w, images/raised-bed-800.jpg 800w, images/raised-bed-1200.jpg 1200w"
    sizes="(max-width: 50rem) 100vw, 70rem"
    width="1200" height="800"
    alt="Volunteers planting leafy greens in a raised garden bed">
</picture>
```

## Recap

- Match image candidates to the layout's actual rendered size.
- Use `picture` when the crop or art direction should change.
- Preserve meaningful alternative text and dimensions on the fallback image.

## References

- [MDN: Responsive images](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_images#responsive_images)
