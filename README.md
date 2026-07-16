# waferMarkdown

**waferMarkdown** is a full‑screen markdown viewer, editor, and export tool.  
Load `.md` files, edit live, and export to HTML or PDF. Clean, minimal, and fast.

Live Demo: [https://wafermarkdown.vercel.app/](https://wafermarkdown.vercel.app/)

---

## Features

- **View & Edit** – toggle between rendered preview and raw markdown editing.
- **File Loading** – open `.md`, `.markdown`, or `.txt` files via the **Load** button or by drag‑and‑drop.
- **Export** – download as:
  - **Markdown** (`.md`)
  - **Standalone HTML** (styled webpage)
  - **PDF** (print‑ready, via browser print dialog)
- **Theme** – switch between light and dark mode (saved in your browser).
- **Font Size** – cycle between small, medium, and large (saved locally).
- **Keyboard Shortcuts** – quick edit actions.
- **Fallback Parser** – works even without an internet connection (built‑in parser); uses [marked](https://marked.js.org/) and [highlight.js](https://highlightjs.org/) if available for enhanced rendering.

---

## How to Use

1. Open `index.html` in any modern browser, or visit the live demo.
2. Load a markdown file using the **Load** button or drag‑and‑drop a file onto the page.
3. Click **Edit** to open the built‑in editor. Modify the content, then click **Apply & close** to update the preview.
4. Export your document using the **.md**, **HTML**, or **PDF** buttons.

> The default content is a manual that explains all features.

---

## Keyboard Shortcuts

| Shortcut        | Action                                   |
|-----------------|------------------------------------------|
| `Ctrl + Enter`  | Apply edits and close the editor         |
| `Escape`        | Discard changes and close the editor     |

---

## Customization

- **Font Size**: click the **Aa** button in the header to cycle through small, medium, and large.
- **Theme**: use the sun/moon toggle to switch between light and dark mode.
- Your preferences for theme and font size are stored in `localStorage` and persist across sessions.

---

## Dependencies

- **marked** (optional) – for advanced markdown parsing and syntax highlighting.  
  Loaded from CDN. If unavailable, a built‑in fallback parser is used.
- **highlight.js** (optional) – for code syntax highlighting.  
  Loaded from CDN. If unavailable, code blocks are still displayed.

All dependencies are loaded via CDN links embedded in the HTML. No installation or build step is required.

---

## License

This project is open source and available under the [MIT License](LICENSE).
