# Responsive Image View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Reserve an image's display area before it loads. Prevent layout movement,
preserve the chosen proportions, and let the image shrink with its parent.

## Layout Suggestions

- Use the container-content layout for the complete view.
- Give the view a finite preferred width that can still shrink with its
  container.
- Use an inner element with percentage padding to reserve the proportions.
- Have the image-rendering process calculate the width and proportions from its
  image records.
- Position the image inside the reserved area.
- Use `object-fit: contain` to preserve image proportions without cropping.

## Structure

```html
<div class="namespace-kexxer-responsive-image-view namespace-kexxer-container">
  <div class="namespace-kexxer-content" style="width: 480px">
    <div class="namespace-kexxer-image-ratio" style="padding-bottom: 56.25%">
      <img src="image.jpg" alt="Description" />
    </div>
  </div>
</div>
```

The inline width and padding percentage represent values normally supplied by an
image-rendering function or process. It can choose the presentation width for
the situation and use stored image dimensions to calculate the correct
proportions before the image loads. The reserved area therefore remains the same
when an image is missing, broken, empty, or delayed.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-responsive-image-view.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link
  rel="stylesheet"
  href="namespace-kexxer-responsive-image-view.css?v=1.0.0"
/>
```

```css
/**
 * Based on Kexxer Responsive Image View guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-responsive-image-view > .namespace-kexxer-content {
  /**
   * This 480px fallback is usually set directly on each content element by the
   * image-rendering process.
   */
  width: 480px;
}

.namespace-kexxer-image-ratio {
  overflow: hidden;
  position: relative;
}

/**
 * The ratio element reserves a rectangle with the image's calculated
 * proportions. The image uses 100% width and height to fill that bounded
 * rectangle. If floating-point rounding makes the ratios slightly different,
 * object-fit preserves the image's proportions and the difference is normally
 * imperceptible.
 */
.namespace-kexxer-image-ratio > img {
  height: 100%;
  left: 0;
  object-fit: contain;
  position: absolute;
  top: 0;
  width: 100%;
}
```

Calculate the height percentage as height divided by width, multiplied by 100. A
16:9 frame uses `56.25%`. Apply that percentage directly to the ratio element's
`padding-bottom` when rendering the image view.

## Future Investigation: `aspect-ratio`

Past experiments with CSS `aspect-ratio` did not produce a dependable
replacement, but the exact failure is not recorded. A future investigation
should test valid, missing, broken, empty, and delayed images before changing
this guidance.
