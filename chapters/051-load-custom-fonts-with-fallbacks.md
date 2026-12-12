# Chapter 051 - Load Custom Fonts with Fallbacks

## What you will learn

Custom fonts can strengthen a site's visual identity, but font files add bytes and may take time to load. A reliable font stack keeps text readable before and after a custom font becomes available.

## Core idea

Declare a locally hosted font with `@font-face`, identify its format and weight, and choose a sensible fallback stack. Use `font-display: swap` so text can appear while the custom font loads. Load only the weights and character ranges the design needs.

## Examples

```css
@font-face {
  font-family: "Garden Sans";
  src: url("fonts/garden-sans-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

body { font-family: "Garden Sans", system-ui, sans-serif; }
```

Keep the font file inside the project and use a relative path. The fallback fonts remain available if the local file fails to load.

```css
@font-face {
  font-family: "Garden Sans";
  src: url("fonts/garden-sans-bold.woff2") format("woff2");
  font-style: normal;
  font-weight: 700;
  font-display: swap;
}

h1, h2 { font-family: "Garden Sans", system-ui, sans-serif; font-weight: 700; }
```

Declare a real bold file for weight 700 instead of accidentally asking the browser to synthesize a weight that the font does not provide.

## Solved exercises

**Question:** What does `font-display: swap` help prevent?

**Answer:** It helps prevent text from remaining invisible while the custom font is loading by allowing a fallback font to display first.

**Exercise:** Add a fallback font stack for headings if the custom font cannot load.

**Solution:**

```css
h1 { font-family: "Garden Sans", Georgia, serif; }
```

## Solved coding challenge

**Challenge:** Define local regular and bold font files and apply them to body text and headings with fallbacks.

**Solution:**

```css
@font-face {
  font-family: "Garden Sans";
  src: url("fonts/garden-regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
@font-face {
  font-family: "Garden Sans";
  src: url("fonts/garden-bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}
body { font-family: "Garden Sans", system-ui, sans-serif; font-weight: 400; }
h1, h2 { font-family: "Garden Sans", system-ui, sans-serif; font-weight: 700; }
```

## Recap

- Keep font files local when that fits the project.
- Provide robust fallback fonts and display text while loading.
- Avoid loading unused weights and oversized font families.

## References

- [MDN: Web fonts](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Web_fonts)
