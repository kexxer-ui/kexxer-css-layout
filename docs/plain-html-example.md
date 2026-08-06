# Plain HTML Example

Parent document: [Kexxer CSS Layout](../README.md)

This standalone document demonstrates the container-content layout and all four
specialized views. It is an example to adapt, not a library to import.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Container-Content View Examples</title>
    <style>
      :root {
        --page-content-width: 600px;
      }

      body {
        color: rgb(0 0 0 / 90%);
        font-family: system-ui, sans-serif;
        margin: 0;
      }

      .view-container {
        box-sizing: border-box;
        display: flex;
        justify-content: center;
        max-width: 100%;
        overflow-wrap: anywhere;
        padding: 10px 20px;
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

      .text-view {
        line-height: 1.5;
        white-space: pre-wrap;
      }

      .text-view > .view-content {
        width: 100%;
      }

      .field-label {
        color: rgb(0 0 0 / 60%);
        display: block;
        font-weight: 600;
        margin-bottom: 4px;
      }

      .field-value {
        box-sizing: border-box;
        color: rgb(0 0 0 / 90%);
        line-height: 1.4;
        min-height: 1.4em;
      }

      .string-editor-view textarea {
        background: transparent;
        border: 1px solid rgb(0 0 0 / 10%);
        border-radius: 5px;
        box-sizing: border-box;
        color: inherit;
        display: block;
        font: inherit;
        line-height: 1.4;
        max-height: 60vh;
        min-height: calc(1.4em + 14px);
        overflow-y: auto;
        padding: 7px 10px;
        resize: none;
        width: 100%;
      }

      .string-editor-view textarea:focus {
        outline: 2px solid Highlight;
        outline-offset: 2px;
      }

      .image-ratio {
        overflow: hidden;
        padding-bottom: 56.25%;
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
    </style>
  </head>
  <body>
    <main class="view-container page-view">
      <div class="view-content">
        <header class="view-container">
          <div class="view-content">
            <h1>Container-Content View Examples</h1>
          </div>
        </header>

        <section class="view-container text-view">
          <div class="view-content" id="text-view-example"></div>
        </section>

        <section class="view-container string-editor-view">
          <div class="view-content">
            <label class="field-label" for="description">Description</label>
            <textarea id="description">
This text box grows so the complete string remains visible.</textarea>
          </div>
        </section>

        <section class="view-container key-value-view">
          <div class="view-content">
            <div class="field-label">Status</div>
            <div class="field-value">Ready</div>
          </div>
        </section>

        <section class="view-container image-view">
          <div class="view-content image-frame">
            <div class="image-ratio">
              <img
                alt="Responsive image example"
                src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='800' height='450'%3E%3Crect width='800' height='450' fill='%23dcecff'/%3E%3C/svg%3E"
              />
            </div>
          </div>
        </section>
      </div>
    </main>

    <script>
      document.querySelector("#text-view-example").textContent =
        "The Readable Text View presents plain text without interpreting it as HTML. Its content fills the main content width, uses dependable line spacing, and wraps long text within the page.\n\nAssigning content with textContent keeps HTML-like strings safe while preserving intentional paragraph breaks. Long URLs and unbroken strings also wrap instead of widening the page.";

      function resizeTextBox(textarea) {
        textarea.style.height = "0";
        textarea.style.height = `${textarea.scrollHeight}px`;
      }

      for (const textarea of document.querySelectorAll("textarea")) {
        textarea.addEventListener("input", () => resizeTextBox(textarea));
        resizeTextBox(textarea);
      }
    </script>
  </body>
</html>
```
