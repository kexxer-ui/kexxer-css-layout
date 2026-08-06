# Key-Value View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present a titled, read-only value. This view complements the string editor view
and uses the same width and wrapping behavior.

## Layout

- Use the container-content layout.
- Place the key or title above the value.
- Use the same secondary-color, semibold label treatment as the String Editor
  View.
- Fill the main content element's width.
- Allow long keys and values to wrap.
- Keep the value selectable.

```html
<div class="view-container key-value-view">
  <div class="view-content">
    <div class="field-label">Status</div>
    <div class="field-value">Ready</div>
  </div>
</div>
```

Use 60% black for labels and 90% black for static values. Keep static values
unpadded and borderless; the editor's border, text cursor, and focus ring
communicate that it is editable.

Test empty, short, multiline, and long unbroken values at wide and narrow parent
widths.
