# Responsive Image View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Reserve an image's display area before it loads. Prevent layout movement,
preserve the chosen proportions, and let the image shrink with its parent.

## Layout Suggestions

- Use the container-content layout for the complete view.
- Fill the main content element's width.
- Use an inner element with percentage padding to reserve the proportions.
- Position the image inside the reserved area.
- Use `object-fit: contain` to preserve image proportions without cropping.

```html
<div class="view-container image-view">
  <div class="view-content image-frame">
    <div class="image-ratio">
      <img src="image.jpg" alt="Description" />
    </div>
  </div>
</div>
```

```css
.image-ratio {
  overflow: hidden;
  padding-bottom: var(--image-height-percentage);
  position: relative;
}

.image-ratio > img {
  height: 100%;
  left: 0;
  object-fit: contain;
  position: absolute;
  top: 0;
  width: 100%;
}
```

Calculate the height percentage as height divided by width, multiplied by 100. A
16:9 frame uses `56.25%`.

## Future Investigation: `aspect-ratio`

Past experiments with CSS `aspect-ratio` did not produce a dependable
replacement, but the exact failure is not recorded. A future investigation
should test valid, missing, broken, empty, and delayed images before changing
this guidance.
