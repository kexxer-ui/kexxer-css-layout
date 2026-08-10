# Readable Text View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present structured textual content at a readable width. Use semantic elements
such as paragraphs, lists, headings, links, quotations, and code where they
express the content's meaning.

## Layout Suggestions

- Use the container-content layout.
- Choose a preferred readable width that can still shrink with its container.
- Use a dependable line height, such as `1.5`.
- Author semantic elements directly or generate them from Markdown.
- Style those elements through another project stylesheet when they need
  specific typography or spacing.
- Allow long unbroken strings to wrap.

## Structure

```html
<article class="namespace-kexxer-container namespace-kexxer-readable-text-view">
  <div class="namespace-kexxer-content">
    <h2>Readable content</h2>
    <p>This content uses semantic HTML elements.</p>
    <ul>
      <li>Paragraphs express prose.</li>
      <li>Lists express related items.</li>
    </ul>
  </div>
</article>
```

A Markdown renderer may generate these elements. For untrusted Markdown, disable
embedded HTML or sanitize the generated HTML before adding it to the document.

## Suggested Styles

Replace `namespace` with a contextual namespace for your company, product, or
page. Keep these adapted styles in a dedicated CSS file, such as
`namespace-kexxer-readable-text-view.css`. The `kexxer` segment is optional.

Start the local implementation at version `1.0.0`, then increment it whenever
you change the local styles or adapt newer Kexxer guidance.

Append `?v=<local-version>` to the stylesheet URL, replacing the placeholder
with the local implementation version. For example:

```html
<link rel="stylesheet" href="namespace-kexxer-readable-text-view.css?v=1.0.0" />
```

```css
/**
 * Based on Kexxer Readable Text View guidance v1.1.0.
 * Local implementation v1.0.0.
 */

.namespace-kexxer-readable-text-view {
  /**
   * Choose a preferred width such as 36em, 600px, or even 1200px.
   */
  --your-preferred-readable-text-default-width: 36em;

  line-height: 1.5;
}

.namespace-kexxer-readable-text-view > .namespace-kexxer-content {
  width: var(--your-preferred-readable-text-default-width);
}
```

Test paragraphs, lists, headings, links, quotations, code, URLs, long unbroken
strings, empty content, and narrow parents. When content is generated from
untrusted Markdown, verify that unsafe HTML cannot enter the document.
