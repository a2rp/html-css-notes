# Chapter 056 - Control Animation Timing and States

## What you will learn

CSS animation has separate controls for timing, repetition, direction, delay, and the styles applied before or after an animation. Understanding them helps keep motion intentional and predictable.

## Core idea

Use keyframes to describe important visual states. Set a short duration, an appropriate easing curve, and the smallest number of iterations that communicates the change. `animation-fill-mode` controls whether keyframe styles apply before or after playback. Avoid infinite motion for nonessential decoration.

## Examples

```css
@keyframes reveal {
  from { opacity: 0; transform: translateY(.75rem); }
  to { opacity: 1; transform: translateY(0); }
}
.welcome { animation: reveal 240ms ease-out 80ms 1 both; }
```

The shorthand sets the name, duration, easing, delay, iteration count, and fill mode. `both` uses the first keyframe during the delay and the final keyframe after the animation ends.

```css
.progress-indicator { animation: breathe 1.2s ease-in-out 2 alternate; }
@keyframes breathe {
  from { opacity: .55; }
  to { opacity: 1; }
}
@media (prefers-reduced-motion: reduce) {
  .welcome, .progress-indicator { animation: none; }
}
```

This progress cue repeats only twice. Reduced-motion settings remove the movement. For a meaningful status change, also provide text so the information does not depend on animation.

## Solved exercises

**Question:** What does `both` do in `animation-fill-mode: both`?

**Answer:** It applies the first keyframe's styles during the delay and keeps the final keyframe's styles after playback.

**Exercise:** Make a one-time animation that changes an alert from transparent to visible and respects reduced-motion preferences.

**Solution:**

```css
@keyframes show-alert { from { opacity: 0; } to { opacity: 1; } }
.alert { animation: show-alert 180ms ease-out 1 both; }
@media (prefers-reduced-motion: reduce) { .alert { animation: none; } }
```

## Solved coding challenge

**Challenge:** Animate a notification entrance once, keep its final state, and provide a static alternative when reduced motion is requested.

**Solution:**

```css
@keyframes notification-enter {
  from { opacity: 0; transform: translateY(.5rem); }
  to { opacity: 1; transform: translateY(0); }
}
.notification { animation: notification-enter 200ms ease-out 1 both; }
@media (prefers-reduced-motion: reduce) {
  .notification { animation: none; opacity: 1; transform: none; }
}
```

## Recap

- Specify timing and repetition deliberately.
- Use fill mode only when the before or after state needs it.
- Keep essential status information in text and respect reduced-motion preferences.

## References

- [MDN: CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
