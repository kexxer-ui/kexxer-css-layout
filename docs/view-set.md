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
- Let contained views fill the View Set content width.
- Clip contained backgrounds and separators to the rounded outer shape.

```html
<section class="view-container view-set">
  <div class="view-content">
    <div class="view-container key-value-view">
      <div class="view-content">
        <div class="field-label">Status</div>
        <div class="field-value">Ready</div>
      </div>
    </div>
  </div>
</section>
```

Test single-row and multi-row sets, long values, narrow containers, and nested
read-only views. Do not place editors inside the set.
