# String Editor View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Use one multiline-capable text box for both logical single-line and multiline
strings. Long values wrap and remain visible while editing.

Normalize unwanted whitespace when a logical single-line value is processed or
stored. The visual control does not need to hide part of the value to enforce
its data format.

## Layout

- Use the container-content layout.
- Place the label above the text box inside the content element.
- Use the same secondary-color, semibold label treatment as the Key-Value View.
- Fill the main content element's width.
- Grow the text box with its content and cap its height, such as at `60vh`.
- Use a defined line height and matching minimum height.
- Use inherited primary text color inside the text box.
- Use a `1px` 10% black border, `5px` radius, and `7px 10px` padding.
- Show focus with a `2px Highlight` outline offset by `2px`.

```html
<div class="view-container string-editor-view">
  <div class="view-content">
    <label class="field-label" for="description">Description</label>
    <textarea id="description"></textarea>
  </div>
</div>
```

Resize on initialization and after every input event:

```js
function resizeTextBox(textarea) {
  textarea.style.height = "0";
  textarea.style.height = `${textarea.scrollHeight}px`;
}
```

Test empty, short, long, multiline, and unbroken strings. Also test controls
that begin hidden, shrink after deletion, and reach the maximum height.
