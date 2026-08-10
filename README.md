# Kexxer CSS Layout

## Guidance For This Document <!-- v0.2.0 -->

- This document has two main `##` sections: Overview and Developer Notes.
- Overview is a short free-form description of what this repository is and
  contains.
- Developer Notes contains `###` subsections, each of which is a bulleted list
  of 1 to 3 items preferably less than 140 characters.
- Developer Notes subsections are meant to be small and specific, like "The Car
  Class", not general, like "Security".
- The bullets describe the subsection topic.
- A Developer Notes subsection may include one code block after its bullets.
- If a Developer Notes subsection needs more than 3 bullets, keep the README
  subsection to exactly 3 bullets: use the first 2 bullets to summarize the
  topic and use the third bullet to link to a fuller document in this
  repository's docs directory.
- Sub-documents may use as many bullets as needed to avoid creating
  sub-sub-documents.
- Sub-documents should reference the repository README as their parent.
- The goal is to fully capture the nature of this repository in one short file
  without making it difficult to read.

## Overview

Kexxer CSS Layout provides concepts and suggested styles for implementing
adaptable layouts within another project. It is guidance, not a library or
dependency.

## Developer Notes

### Adaptation

- Use these examples as solid starting points, not fixed implementations.
- Choose class names and implementation details that fit the target project.
- Append `?v=<local-version>` to each stylesheet URL so local version changes
  invalidate cached copies.

### Container-Content Layout

- Use a container-content view for every logical item on a page.
- The container centers the content when space is available and allows it to
  shrink when space is limited.
- [Read the layout details](docs/container-content-layout.md).

### Page Items

- Use `main` or a deeper safe element as a local root when useful.
- Let each child view choose a finite preferred width within that local root.
- Place a control's label above the control inside its content element.

### View Set

- Group related read-only views inside a container-content view with a subtle
  shared surface.
- Keep editors outside View Sets.
- [Read the View Set details](docs/view-set.md).

### Readable Text View

- Present semantic textual content at a finite readable width.
- Author elements directly or generate them through safely handled Markdown.
- [Read the dependable text-view details](docs/readable-text-view.md).

### String Editor View

- Use one multiline-capable text box for both logical single-line and multiline
  string values so long content remains visible.
- Grow the text box with its content and cap its height to preserve the
  surrounding page layout.
- [Read the string-editor details](docs/string-editor-view.md).

### Key-Value View

- Pair a key or title with a read-only value using an intentional finite width.
- Let long values wrap so displayed information remains visible without
  horizontal scrolling.
- [Read the key-value details](docs/key-value-view.md).

### Button View

- Present one to four related links or actions in a wrapping button container.
- Use the local root's active color for primary, secondary, hover, active, and
  focus treatments.
- [Read the Button View details](docs/button-view.md).

### Responsive Image View

- Use three elements to reserve an image area that scales while maintaining its
  proportions.
- The outer element sets width, the inner element sets proportions, and the
  image is contained within both.
- [Read the responsive image details](docs/responsive-image-view.md).

### Example Page

- [View every example on the live GitHub Pages site](https://kexxer-ui.github.io/kexxer-css-layout/).
- [Read about the standalone HTML example and find its source](docs/plain-html-example.md).

### License

- This project is available under the [MIT License](LICENSE).
