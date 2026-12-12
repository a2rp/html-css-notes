# Chapter 053 - Validate HTML and Audit Accessibility

## What you will learn

Testing HTML and accessibility is more than checking whether a page looks correct. A page needs valid structure, useful names, keyboard access, readable content, and understandable feedback.

## Core idea

Check document structure and required attributes, then test the page with a keyboard and realistic content. Automated checks can find some problems, but human review is still needed to judge clarity, reading order, and whether alternative text communicates the right information.

## Examples

```html
<form>
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" autocomplete="email" required>
  <button type="submit">Join</button>
</form>
```

This control has an associated label, a useful input type, a submitted name, and a required constraint. Test what happens when the field is empty and when its value is malformed.

```text
Review a page manually:
1. Move through links and controls with Tab and Shift+Tab.
2. Activate controls with Enter or Space where appropriate.
3. Zoom in and check that content does not disappear or require two-way scrolling.
4. Submit forms empty and with invalid values.
5. Check headings, labels, alternative text, contrast, and error instructions.
```

Manual checks expose problems that a screenshot cannot show, such as missing focus indicators, confusing link names, or an error that is communicated only by color.

## Solved exercises

**Question:** Can an automated accessibility scan prove that alternative text is meaningful?

**Answer:** No. It can detect a missing alt attribute, but a person must judge whether the text communicates the image's relevant meaning.

**Exercise:** Identify two keyboard checks for a navigation menu.

**Solution:** Tab to each link and confirm focus is visible. Then activate each link with Enter and verify that its destination is correct.

## Solved coding challenge

**Challenge:** Create a checklist for reviewing a registration page and fix a form whose only field name is shown as placeholder text.

**Solution:**

```html
<label for="full-name">Full name</label>
<input id="full-name" name="fullName" autocomplete="name" required>
```

```text
Review checklist:
- Every control has a visible, associated label.
- Keyboard focus is visible and follows a logical order.
- Required fields and errors are explained in text.
- Heading levels and landmarks describe the page structure.
- Images have useful alternative text or empty alt when decorative.
- Text remains readable when enlarged and at narrow widths.
```

## Recap

- Combine automated checks with manual review.
- Test keyboard, zoom, form errors, and realistic content.
- Verify the meaning of labels and alternative text, not just their presence.

## References

- [W3C Nu HTML Checker](https://validator.w3.org/nu/)
