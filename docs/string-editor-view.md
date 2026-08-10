# String Editor View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Use one multiline-capable text box for both logical single-line and multiline
strings. Long values wrap and remain visible while editing.

Normalize unwanted whitespace when a logical single-line value is processed or
stored. The visual control does not need to hide part of the value to enforce
its data format.

## Layout Suggestions

- Use the container-content layout.
- Place a normal-weight, 90% black label above the text box.
- Give the view a finite default content width, such as `600px`.
- Grow the text box with its content and cap its height, such as at `60vh`.
- Use a defined line height and matching minimum height.
- Use inherited primary text color inside the text box.
- Give the text box a `1px` 10% black border, `5px` radius, and `7px 10px`
  padding.
- Show focus with a `2px` active-color outline offset by `2px`.

## Structure

```html
<div class="namespace-kexxer-string-editor-view namespace-kexxer-container">
  <div class="namespace-kexxer-content">
    <label class="namespace-kexxer-editor-label" for="description"
      >Description</label
    >
    <textarea id="description"></textarea>
  </div>
</div>
```

The suggested styles use a `600px` default content width. Set another finite
width directly on a particular content element when that editor instance needs
one.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-string-editor-view.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link rel="stylesheet" href="namespace-kexxer-string-editor-view.css?v=1.0.0" />
```

```css
/**
 * Based on Kexxer String Editor View guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-string-editor-view > .namespace-kexxer-content {
  width: 600px;
}

.namespace-kexxer-editor-label {
  color: rgb(0 0 0 / 90%);
  display: block;
  font-size: inherit;
  font-weight: 400;
  margin-bottom: 4px;
}

.namespace-kexxer-string-editor-view textarea {
  background: transparent;
  border: 1px solid rgb(0 0 0 / 10%);
  border-radius: 5px;
  box-sizing: border-box;
  color: inherit;
  display: block;
  font: inherit;
  line-height: 1.4;
  max-height: 60vh;
  min-height: calc(1.4em + 14px);
  overflow-y: auto;
  padding: 7px 10px;
  resize: none;
  width: 100%;
}

.namespace-kexxer-string-editor-view textarea:focus {
  outline: 2px solid var(--namespace-kexxer-active-color);
  outline-offset: 2px;
}
```

Resize on initialization and after every input event. If the editor is hidden
during initialization, resize it again after it becomes visible.

```js
function resizeTextBox(textarea) {
  textarea.style.height = "0";
  textarea.style.height = `${textarea.scrollHeight}px`;
}
```

Test empty, short, long, multiline, and unbroken strings. Also test controls
that begin hidden and are resized after becoming visible, shrink after deletion,
and reach the maximum height.
