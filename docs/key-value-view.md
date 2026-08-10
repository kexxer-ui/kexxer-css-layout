# Key-Value View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present a titled, read-only value inside a View Set.

## Layout Suggestions

- Use the container-content layout.
- Place the key on the left and the value on the right.
- Use the same normal-weight, 90% black label treatment as other views.
- Use 60% black for the read-only value.
- Give the view a finite default content width, such as `600px`.
- Allow long keys and values to wrap.
- Keep the value selectable.
- Use flex wrapping so the value moves below when the key and value no longer
  fit together.

## Structure

```html
<div class="namespace-kexxer-key-value-view namespace-kexxer-container">
  <div class="namespace-kexxer-content">
    <div class="namespace-kexxer-field-label">Status</div>
    <div class="namespace-kexxer-field-value">Ready</div>
  </div>
</div>
```

Keep the row itself unrounded. Its View Set supplies the shared surface, outer
border, rounded corners, and separators.

Give each key and value a maximum width such as `80%`. Apply `margin-left: auto`
and right alignment to the value so its alignment remains consistent before and
after it wraps.

The suggested styles use a `600px` default content width. Set another finite
width directly on a particular content element when that instance needs one.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-key-value-view.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link rel="stylesheet" href="namespace-kexxer-key-value-view.css?v=1.0.0" />
```

```css
/**
 * Based on Kexxer Key-Value View guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-key-value-view > .namespace-kexxer-content {
  align-items: center;
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  overflow-wrap: break-word;
  padding: 10px 12px;
  width: 600px;
}

.namespace-kexxer-key-value-view > .namespace-kexxer-content > * {
  max-width: 80%;
}

.namespace-kexxer-field-label {
  color: rgb(0 0 0 / 90%);
  font-size: inherit;
  font-weight: 400;
}

.namespace-kexxer-field-value {
  box-sizing: border-box;
  color: rgb(0 0 0 / 60%);
  line-height: 1.4;
  margin-left: auto;
  min-height: 1.4em;
  text-align: right;
}
```

Test empty, short, multiline, and long unbroken values at wide and narrow parent
widths.
