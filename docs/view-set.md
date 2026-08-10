# View Set

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Group related read-only views on one subtle surface. A View Set is itself a
container-content view whose content contains other views.

Keep editors outside View Sets so editable and read-only content remain easy to
distinguish.

## Layout Suggestions

- Give the content element a subtle background, border, and rounded corners.
- Put separators between contained views rather than outlining every row.
- Give the View Set a finite default content width, such as `600px`.
- Let contained views use finite widths appropriate to the set.
- Clip contained backgrounds and separators to the rounded outer shape.

## Structure

```html
<section class="namespace-kexxer-view-set namespace-kexxer-container">
  <div class="namespace-kexxer-content">
    <div class="namespace-kexxer-key-value-view namespace-kexxer-container">
      <div class="namespace-kexxer-content">
        <div class="namespace-kexxer-field-label">Status</div>
        <div class="namespace-kexxer-field-value">Ready</div>
      </div>
    </div>
  </div>
</section>
```

The suggested styles use a `600px` default content width. Set another finite
width directly on a particular View Set content element when that instance needs
one. Give its contained views widths appropriate to that set.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-view-set.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link rel="stylesheet" href="namespace-kexxer-view-set.css?v=1.0.0" />
```

```css
/**
 * Based on Kexxer View Set guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-view-set > .namespace-kexxer-content {
  background: rgb(0 0 0 / 4%);
  border: 1px solid rgb(0 0 0 / 10%);
  border-radius: 10px;
  box-sizing: border-box;
  overflow: hidden;
  width: 600px;
}

.namespace-kexxer-view-set
  .namespace-kexxer-key-value-view
  + .namespace-kexxer-key-value-view {
  border-top: 1px solid rgb(0 0 0 / 10%);
}
```

Test single-row and multi-row sets, long values, narrow containers, and nested
read-only views. Do not place editors inside the set.
