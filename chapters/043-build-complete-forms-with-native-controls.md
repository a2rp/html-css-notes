# Chapter 043 - Build Complete Forms with Native Controls

## What you will learn

Forms can collect names, choices, dates, messages, and files. Native controls provide useful browser behavior when their labels, names, and input types are correct.

## Core idea

Every submitted control needs a `name`. Connect a visible `label` to each control. Group related options with `fieldset` and `legend`. Use built-in constraints such as `required`, `min`, `max`, and `maxlength` for immediate feedback, while validating submitted data again on the server.

## Examples

```html
<form action="/register" method="post">
  <label for="full-name">Full name</label>
  <input id="full-name" name="fullName" autocomplete="name" required>

  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="email" required>

  <label for="seats">Number of seats</label>
  <input id="seats" name="seats" type="number" min="1" max="4" value="1">
  <button type="submit">Register</button>
</form>
```

`name` becomes the submitted key, while `id` connects the label. An email input can catch a malformed address, but it cannot prove that the address belongs to a real person.

```html
<fieldset>
  <legend>Choose a session</legend>
  <label><input type="radio" name="session" value="morning" required> Morning</label>
  <label><input type="radio" name="session" value="afternoon"> Afternoon</label>
</fieldset>

<label for="interests">Topics</label>
<select id="interests" name="interest" required>
  <option value="">Choose one</option>
  <option value="soil">Healthy soil</option>
  <option value="herbs">Growing herbs</option>
</select>
```

Radio buttons with the same name form one choice group. A select menu should include an intentional empty prompt when a choice is required.

## Solved exercises

**Question:** Why is a placeholder not a substitute for a label?

**Answer:** Placeholder text can disappear during entry and may be difficult to read. A label remains available and programmatically names the control.

**Exercise:** Make a required message field that allows up to 500 characters and shows how many characters are allowed in helper text.

**Solution:**

```html
<label for="message">Message</label>
<textarea id="message" name="message" maxlength="500" required aria-describedby="message-help"></textarea>
<p id="message-help">Maximum length: 500 characters.</p>
```

## Solved coding challenge

**Challenge:** Build an accessible workshop signup form with name, email, one session choice, a checkbox for updates, and a submit button.

**Solution:**

```html
<form action="/register" method="post">
  <label for="name">Name</label>
  <input id="name" name="name" autocomplete="name" required>

  <label for="email-address">Email address</label>
  <input id="email-address" name="email" type="email" autocomplete="email" required>

  <fieldset>
    <legend>Session</legend>
    <label><input type="radio" name="session" value="morning" required> Morning</label>
    <label><input type="radio" name="session" value="afternoon"> Afternoon</label>
  </fieldset>

  <label><input type="checkbox" name="updates" value="yes"> Send me occasional updates</label>
  <button type="submit">Sign up</button>
</form>
```

## Recap

- Labels and names serve different purposes, and both matter.
- Group related controls with `fieldset` and `legend`.
- Native validation helps people, but submitted data still needs server-side validation.

## References

- [MDN: HTML forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
