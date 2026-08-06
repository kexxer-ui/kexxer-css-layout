# Container-Content Layout

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Use this layout for every logical item on a page. Each item has a container and
one direct content child. Views may contain other views.

Make the `main` element the page-level container. Its content element declares
the page width and contains the other views. Nested views naturally fill that
shared width instead of declaring unrelated widths.

Implement the concept using the target project's existing language, framework,
naming, and style organization. This repository is guidance, not a dependency.

## Structure

```html
<div class="view-container">
  <div class="view-content">View content</div>
</div>
```

## Suggested Styles

```css
.view-container {
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  max-width: 100%;
  overflow-wrap: anywhere;
}

.view-content {
  max-width: 100%;
}

.page-view > .view-content {
  width: var(--page-content-width);
}

.page-view .view-container > .view-content {
  width: 100%;
}

.page-view .view-container {
  padding-left: 0;
  padding-right: 0;
}
```

## Container

- Consume the width made available by the parent.
- Center the content when extra width is available.
- Keep padding inside the available width.
- Prevent long text from breaking the page layout.
- Apply view-specific padding here.
- Avoid repeating the page's horizontal padding on nested views.

## Content

- Declare the page's preferred width on the main content element.
- Let nested view content fill the main content width.
- Shrink to the container's available width.
- Contain every element that presents the view.

Test wide, narrow, and extremely narrow parents. Include long unbroken content
and children with intrinsic widths.
