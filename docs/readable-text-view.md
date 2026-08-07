# Readable Text View

Parent document: [Kexxer CSS Layout](../README.md)

## Purpose

Present plain text safely at a readable width. Do not parse markup or accept
HTML; assign the string using `textContent`.

## Layout Suggestions

- Use the container-content layout.
- Fill the main content element's width.
- Use a dependable line height, such as `1.5`.
- Preserve intentional line breaks with `white-space: pre-wrap`.
- Avoid indentation around literal HTML text because `pre-wrap` preserves it.
- Allow long unbroken strings to wrap.

```css
.text-view {
  line-height: 1.5;
  white-space: pre-wrap;
}

.text-view > .view-content {
  width: 100%;
}
```

Test empty text, line breaks, HTML-like text, URLs, long words, and narrow
parents. Confirm that HTML-like text is displayed rather than interpreted.
