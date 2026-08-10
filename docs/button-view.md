# Button View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present one or more related actions in a wrapping button container. One button
is common; three or four should remain comfortable when space permits and wrap
when it does not.

Use `a` elements with `href` attributes for navigation and `button` elements for
actions. Give every control an accessible name that clearly describes its
result.

## Layout Suggestions

- Use the container-content layout for the complete view.
- Give the view a finite default content width, such as `600px`.
- Center one button and keep multiple buttons together with a consistent gap.
- Let buttons wrap when their combined width no longer fits.
- Use a filled primary style and an outlined secondary style.
- Fill the secondary style on hover, as shown in the reference treatment.
- Use the local root's active color for buttons, active states, and focus
  outlines.

## Structure

```html
<div class="namespace-kexxer-button-view namespace-kexxer-container">
  <div class="namespace-kexxer-content">
    <a
      class="namespace-kexxer-button namespace-kexxer-button-primary"
      href="/learn-more"
      >Learn more</a
    >
    <button
      class="namespace-kexxer-button namespace-kexxer-button-secondary"
      type="button"
    >
      Compare
    </button>
  </div>
</div>
```

Use `button` for every button-like form control instead of
`input type="button"`, `input type="submit"`, or `input type="reset"`. Set its
`type` explicitly because `button` defaults to `submit` when associated with a
form.

A submit button can provide a machine-facing value independently from its
visible content:

```html
<button
  class="namespace-kexxer-button namespace-kexxer-button-primary"
  type="submit"
  name="action"
  value="save"
>
  Save changes
</button>
```

When this button submits a form, it contributes `action=save`. Its visible label
can change without changing that submitted value. A `button` may also contain
icons, status indicators, or other phrasing that an input's `value` attribute
cannot provide.

This recommendation applies to button-like inputs, not text fields, checkboxes,
radio buttons, file controls, or other inputs with different semantics. Set
another finite width directly on a particular content element when that Button
View instance needs one.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-button-view.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link rel="stylesheet" href="namespace-kexxer-button-view.css?v=1.0.0" />
```

```css
/**
 * Based on Kexxer Button View guidance v1.0.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-button-view > .namespace-kexxer-content {
  align-items: center;
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
  width: 600px;
}

.namespace-kexxer-button {
  align-items: center;
  appearance: none;
  background: transparent;
  border: 2px solid var(--namespace-kexxer-active-color);
  border-radius: 999px;
  box-sizing: border-box;
  color: var(--namespace-kexxer-active-color);
  cursor: pointer;
  display: inline-flex;
  font: inherit;
  justify-content: center;
  line-height: 1.2;
  margin: 0;
  max-width: 100%;
  min-height: 44px;
  min-width: 140px;
  padding: 10px 20px;
  text-align: center;
  text-decoration: none;
}

.namespace-kexxer-button-primary,
.namespace-kexxer-button-secondary:hover {
  background: var(--namespace-kexxer-active-color);
  color: white;
}

.namespace-kexxer-button:focus-visible {
  outline: 3px solid var(--namespace-kexxer-active-color);
  outline-offset: 3px;
}

.namespace-kexxer-button:active {
  filter: brightness(90%);
}
```

Choose an active color that maintains readable contrast with white button text
and the local background. Test one through four controls, long labels, keyboard
focus, hover, active state, wrapping, and extremely narrow parents.
