# Chapter 049 - Manage Overflow, Scrolling, and Stacking

## What you will learn

Overflow controls content that is larger than its box. Stacking controls which overlapping elements appear in front. These rules help solve clipped menus, sideways scrolling, and overlays that appear behind the wrong layer.

## Core idea

Use `overflow: auto` when a region should scroll only when needed. Avoid hiding content just to remove a scrollbar. A `z-index` value is compared within a stacking context, so a very large number cannot escape a lower ancestor stacking context. Prefer a small, documented layer scale.

## Examples

```css
.code-sample { max-width: 100%; overflow-x: auto; }
.long-word { overflow-wrap: anywhere; }
.sticky-heading { position: sticky; inset-block-start: 0; background: white; }
```

The code sample can scroll horizontally instead of widening the entire page. Long text can wrap. Sticky positioning needs an inset such as `top` or its logical equivalent to know where to stick.

```css
.card { position: relative; isolation: isolate; }
.card__badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; z-index: 1; }
.dialog-backdrop { position: fixed; inset: 0; z-index: 100; background: rgb(0 0 0 / 50%); }
```

`isolation: isolate` creates a local stacking context for the card's own layers. A project should define a few intentional layer levels rather than assigning arbitrary huge values.

## Solved exercises

**Question:** Why might `z-index: 999999` fail to put a child above an element outside its parent stacking context?

**Answer:** The child remains constrained inside its ancestor stacking context. The ancestor's level is compared with other contexts, not the child's large number alone.

**Exercise:** Keep a long code line inside a panel without causing the whole page to overflow.

**Solution:**

```css
.code-panel { max-width: 100%; overflow-x: auto; }
```

## Solved coding challenge

**Challenge:** Create a scrollable table region and a badge layered within a card. Prevent long content from pushing the card wider than its grid cell.

**Solution:**

```css
.grid-card { min-width: 0; overflow-wrap: anywhere; }
.table-scroll { max-width: 100%; overflow-x: auto; }
.card { position: relative; isolation: isolate; }
.card__badge { position: absolute; inset-block-start: .5rem; inset-inline-end: .5rem; z-index: 1; }
```

## Recap

- Choose an overflow behavior that keeps content reachable.
- Treat stacking contexts as local layers.
- Use sticky positioning with a clear inset and check that ancestors do not interfere.

## References

- [MDN: CSS overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow)
