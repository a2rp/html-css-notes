# Chapter 054 - Adapt Components with Container Queries

## What you will learn

Viewport media queries respond to the browser window. Container queries let a component respond to the space provided by its parent, which is useful when the same component appears in different page regions.

## Core idea

Give a containing element a query type, then style a descendant when that container reaches a condition. Keep a sensible default style for browsers or contexts where the query does not apply.

## Examples

```css
.product-slot { container-type: inline-size; }
.product-card { display: block; }

@container (min-width: 34rem) {
  .product-card { display: grid; grid-template-columns: 10rem minmax(0, 1fr); gap: 1rem; }
}
```

The card changes according to the width of its `product-slot`, not the full viewport. This makes it reusable in a sidebar and a wide main column.

```css
.notice-region { container: notices / inline-size; }
.notice { padding: 1rem; }
@container notices (min-width: 28rem) {
  .notice { display: flex; align-items: center; justify-content: space-between; gap: 1rem; }
}
```

Named containers can make a rule's intent easier to follow when a page contains multiple query containers.

## Solved exercises

**Question:** What is the key difference between a media query and a container query?

**Answer:** A media query responds to the viewport or device environment. A container query responds to the size or state of a designated ancestor container.

**Exercise:** Make a card display as a row only when its container is at least 30rem wide.

**Solution:**

```css
.card-area { container-type: inline-size; }
.card { display: block; }
@container (min-width: 30rem) { .card { display: grid; grid-template-columns: 8rem 1fr; gap: 1rem; } }
```

## Solved coding challenge

**Challenge:** Create a reusable class card that stacks by default and places its image beside its text only when the containing region has enough width.

**Solution:**

```html
<div class="class-slot">
  <article class="class-card">
    <img src="images/soil-class.jpg" alt="Learners examining garden soil" width="480" height="320">
    <div><h2>Healthy soil</h2><p>Learn how to build a living garden bed.</p></div>
  </article>
</div>
```

```css
.class-slot { container-type: inline-size; }
.class-card img { display: block; width: 100%; height: auto; }
@container (min-width: 32rem) {
  .class-card { display: grid; grid-template-columns: minmax(10rem, 1fr) 2fr; gap: 1rem; align-items: center; }
}
```

## Recap

- Use container queries for components that can live in differently sized regions.
- Give the parent a query container and style its descendants.
- Keep the default layout useful before the query condition is met.

## References

- [MDN: CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
