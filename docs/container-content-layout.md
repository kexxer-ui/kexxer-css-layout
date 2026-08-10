# Container-Content Layout

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Use this layout for every logical item on a page. Each item has a container and
one direct content child. Views may contain other views.

Choose a local root element for these styles. It may be the `main` element or an
element deeper in an existing page where applying the layout is safe. Its
content element declares the available content width and contains the other
views. Nested views fit within that shared width while retaining preferred
widths suited to their own content and behavior.

The local root may also be a container itself. In that case, place both the
local root class and the container class on the same element.

Implement the concept using the target project's existing language, framework,
naming, and style organization. This repository is guidance, not a dependency.

## Structure

Add a view-specific class for the styles and behavior of each particular view.

```html
<div class="my-view-class-name namespace-kexxer-container">
  <div class="namespace-kexxer-content">View content</div>
</div>
```

## Suggested Styles

Replace `namespace` below with a contextual namespace for your company, product,
or page. The namespace may contain more than one word and should use kebab case.

The `kexxer` segment is optional. Keep it when it helps distinguish these styles
from other container and content styles, replace it with your own identifier, or
remove it when the contextual namespace is sufficient.

Keep the adapted styles together in a CSS file dedicated to this layout. Start
the local implementation at version `1.0.0`, then increment it whenever you
change the local styles or adapt a newer version of the Kexxer guidance. A
suggested filename is `namespace-kexxer-container-content-layout.css`; replace
`namespace` and optionally keep, replace, or remove `kexxer` as described above.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link
  rel="stylesheet"
  href="namespace-kexxer-container-content-layout.css?v=1.0.0"
/>
```

```css
/**
 * Based on Kexxer Container-Content Layout guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-container {
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  max-width: 100%;
  overflow-wrap: anywhere;
}

.namespace-kexxer-content {
  max-width: 100%;
}
```

### Local Root Integration Example

There are two common local-root scenarios.

#### Main Element

Use the `main` element as a local root when it organizes a space containing
child views. It may provide container behavior such as vertical centering for
short pages, but it usually does not impose padding or a shared width limit.
Each child view remains responsible for its own spacing and preferred width.

#### Shared-width Container

Use a local root to establish a shared outer width limit for forms or other
groups of child views. Choose this approach only when that limit is appropriate
for every child view.

For example, a region containing mostly text and one wide image may not benefit
from a shared width limit. Letting each child view choose its own preferred
width allows text, images, and other content to satisfy their different layout
needs.

The HTML and CSS below demonstrate the shared-width container scenario. The
local root establishes the space available to its child views, while each child
view may still choose a smaller preferred width.

We strongly suggest adding a dedicated class named
`namespace-unique-root-id-kexxer-local-root` to each local root. Replace
`namespace` with the contextual namespace and `unique-root-id` with a kebab-case
identifier unique to that root's situation. For example, an About page local
root for IBM could use `ibm-about-page-kexxer-local-root`. This identifies the
element as a Kexxer local root while keeping its integration rules specific to
that location.

The local root's parent and the surrounding website do not need to use Kexxer
classes or follow Kexxer guidance. They may, but this class marks the boundary
where the local integration begins. Use the same class in local styles when
customizing the root so those rules remain visibly associated with that specific
situation.

```html
<div
  class="namespace-unique-root-id-kexxer-local-root namespace-kexxer-container"
>
  <div class="namespace-kexxer-content">
    <!-- Other elements and Container-Content Layouts may appear here. -->
  </div>
</div>
```

The following rules demonstrate how a website might integrate the layout within
a local root. Place these project-specific rules in an existing local stylesheet
or a `<style>` block, not in the dedicated Container-Content Layout file. Adapt
them to the structure and desired presentation of your website.

```css
.namespace-unique-root-id-kexxer-local-root {
  /**
   * Sets the shared active color for focus UI, buttons, and active states.
   */
  --namespace-kexxer-active-color: #0071e3;

  /**
   * Sets the preferred width for content within the local root.
   */
  --local-content-width: 600px;
}

/**
 * Sets the preferred width on content that is a direct child of the local root.
 */
.namespace-unique-root-id-kexxer-local-root > .namespace-kexxer-content {
  width: var(--local-content-width);
}
```

## Container

- Consume the width made available by the parent.
- Center the content when extra width is available.
- Keep padding inside the available width.
- Prevent long text from breaking the page layout.
- Apply view-specific padding here.
- Avoid repeating the local root's horizontal padding on nested views.

## Content

- Often, a local-root Container-Content Layout contains multiple child views and
  establishes a shared outer width limit for them.
- Every child view using Container-Content Layout will shrink to its container's
  available width.
- For each view, choose the widest acceptable finite width instead of using
  `100%` as its preferred width. Even a large value such as `3200px`, while
  uncommon outside image-oriented views, is appropriate if it genuinely
  represents the widest presentation you would accept.
  - This prevents the view from exceeding its intentionally chosen width on
    wider displays.
  - A view inside a local root may still choose its own smaller preferred width.

Test wide, narrow, and extremely narrow parents. Include long unbroken content
and children with intrinsic widths.
