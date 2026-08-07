# Key-Value View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present a titled, read-only value inside a View Set.

## Layout Suggestions

- Use the container-content layout.
- Place the key on the left and the value on the right.
- Use the same normal-weight, 90% black label treatment as other views.
- Use 60% black for the read-only value.
- Fill the main content element's width.
- Allow long keys and values to wrap.
- Keep the value selectable.
- Use flex wrapping so the value moves below when the key and value no longer
  fit together.

```html
<div class="view-container key-value-view">
  <div class="view-content">
    <div class="field-label">Status</div>
    <div class="field-value">Ready</div>
  </div>
</div>
```

Keep the row itself unrounded. Its View Set supplies the shared surface, outer
border, rounded corners, and separators.

Give each key and value a maximum width such as `80%`. Apply `margin-left: auto`
and right alignment to the value so its alignment remains consistent before and
after it wraps.

Test empty, short, multiline, and long unbroken values at wide and narrow parent
widths.
