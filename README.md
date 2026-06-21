# Portable HTML Editor

A **fully self-contained, single-file HTML editor** that runs locally in your
browser — no installation, no build step, no internet connection required.
Just open `editor.html` and start editing.

It shows your **source code on the left** and a **live, editable preview on the
right**, and keeps the two in sync both ways.

![split view: code on the left, live preview on the right](#)

---

## Quick start

1. Download `editor.html`.
2. **Double-click it** (or right-click → *Open with* → your browser).
3. That's it — start typing, or click **📂 Open** to load an existing file.

Because everything (HTML, CSS, and JavaScript) lives in that one file, you can
copy it onto a USB stick, email it to yourself, or drop it in any folder and it
will just work. It's completely portable.

---

## Features

### File operations
| Button | What it does |
| --- | --- |
| **📄 New** | Start a fresh document (asks before discarding unsaved work). |
| **📂 Open** | Load an existing `.html` / `.htm` file from disk. |
| **💾 Save** | Write your changes **back to the file you opened** (see browser note below). |
| **📝 Save As** | Save to a new file / choose a location. |
| **⬇️ Download** | Export the current HTML as a downloaded copy. |

You can also **drag-and-drop** an HTML file anywhere onto the window to open it.

### Two-way editing
- **Edit the code** on the left → the preview updates live.
- **Edit the preview** on the right → click anywhere and type; the code updates
  automatically.

### Selection sync (GUI → code)
**Drag-select any text in the preview** and the matching text is automatically
selected and scrolled into view in the code editor — so you can immediately edit
the right spot. (Toggle this with the *“Sync selection → code”* checkbox.)

> A single click in the preview just places the cursor for editing; a
> drag-selection is what jumps to the code.

### Rich-text toolbar (acts on the live preview)
Bold, italic, underline, strikethrough, clear formatting, headings &
paragraph styles, font size, text & highlight colour, ordered/unordered lists,
indent/outdent, left/center/right alignment, links, images, horizontal rules,
and undo/redo. Every rich-text edit is written straight back into the code.

### 📧 Newsletter & email tools
Editing HTML email is different from web pages (table layouts, inline styles,
~600px widths, dark-mode inboxes). These tools are built for it:

- **🎯 Inline CSS** — converts your `<style>` rules into inline `style="..."`
  attributes, respecting CSS specificity (existing inline styles win). This is
  essential for email, since Gmail and many clients strip `<head>` styles.
  Media queries and `:hover` rules are left in `<style>` (they can't be inlined).
- **🧱 Blocks** — insert email-safe, table-based components: button, two/three
  columns, hero image, image + text, heading, divider, spacer, and a social footer.
- **Preview widths** — switch the preview between **📱 mobile (375px)**,
  **✉️ email (600px)**, and **🖥️ full width** to test responsiveness.
- **🌙 Dark backdrop** — preview against a dark background to check how it looks
  in dark-mode inboxes.
- **▦ Table builder** — generate an N×M table (with optional header/borders).
- **🏷 Merge tags** — insert personalization placeholders like `{{first_name}}`,
  and turn on **“Sample data”** to preview them filled in with example values
  (your code keeps the real tags).

### ⚡ Authoring speed
- **Emmet expansion** — type an abbreviation and press <kbd>Tab</kbd>:
  `ul>li.item$*3`, `table>tr*2>td*3`, `.card>h2{Title}+p{Body}`, etc.
- **Auto-tags** — typing `<div>` inserts the matching `</div>`, and
  <kbd>Enter</kbd> keeps your indentation (and opens a block when between tags).
  (Both toggleable.)
- **Matching-tag highlight** — the open/close tag pair around your cursor is
  highlighted.

### 🛠 Production & quality
- **✨ Format** — beautify / re-indent messy HTML (keeps `<pre>`, `<script>`,
  `<style>`, and `<textarea>` content verbatim).
- **🗜 Minify** — strip comments and collapse whitespace for production.
- **✓ Validate** — find unclosed / mismatched / stray tags (click a result to
  jump to that line).
- **🔗 Check links** — list empty/placeholder links and images missing `alt` text.
- **📑 Templates** — start instantly from Blank, Basic page, **Newsletter**,
  Landing page, or Article.

### 💾 Safety & assets
- **Autosave** — your work is continuously saved in the browser; if you close or
  crash, a **Restore** bar offers to bring it back.
- **🖼 Embed image** — pick (or drag-drop) an image and it's embedded as a base64
  data URI, keeping the file completely self-contained.
- **Link & alt checker** (see above) for accessibility & email best-practice.

### Code editor
- Syntax highlighting for tags, attributes, strings, entities, comments & doctype
- Line numbers and matching-tag highlight
- `Tab` expands Emmet abbreviations (or inserts two spaces)
- Live character & line counts and a cursor position (Ln/Col) indicator

### Other goodies
- **🔍 Find & Replace** — with match count, match-case, and replace-all.
- **View modes** — split, code-only, or preview-only.
- **Draggable splitter** to resize the two panes.
- **🌙 / ☀️ Light & dark themes** (your choice is remembered).
- **Unsaved-changes warning** before you close the tab.

### Keyboard shortcuts
| Shortcut | Action |
| --- | --- |
| `Ctrl/Cmd + S` | Save |
| `Ctrl/Cmd + O` | Open |
| `Ctrl/Cmd + N` | New |
| `Ctrl/Cmd + F` | Find & replace |
| `Tab` | Expand Emmet abbreviation (in code) |
| `Ctrl/Cmd + B / I / U` | Bold / italic / underline (while editing the preview) |
| `Esc` | Close the find bar |

---

## Suggested newsletter workflow

1. Click **📑 Templates → Newsletter** for a ready-made, 600px email scaffold.
2. Add content with the **🧱 Blocks** menu (buttons, columns, hero, footer…) and
   the rich-text toolbar.
3. Insert **🏷 merge tags** like `{{first_name}}`, and tick **“Sample data”** to
   preview them filled in.
4. Check responsiveness with the **📱 / ✉️ / 🖥️** preview widths and the
   **🌙 dark backdrop**.
5. Run **🔗 Check links** and **✓ Validate** to catch issues.
6. Click **🎯 Inline CSS** so styles survive email clients, then **⬇️ Download**
   (or **💾 Save**) the result and paste it into your email platform.

---

## A note on the **Save** button and your browser

Saving changes **directly back to the original file** uses the browser's
[File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API).

- ✅ **Chrome, Edge, Opera, and other Chromium-based browsers** — full support.
  **Open** a file, edit it, hit **Save**, and the file on disk is updated in
  place. The status bar shows **“Save: to file”**.
- ⚠️ **Firefox & Safari** — these browsers don't support writing back to disk,
  so **Save** automatically falls back to **downloading** the file. The status
  bar shows **“Save: download”**. **Open**, live editing, formatting, and
  **Download** all still work normally.

For the best experience with true in-place saving, open `editor.html` in a
Chromium-based browser.

---

## Privacy

Everything runs **100% locally** in your browser. No file ever leaves your
computer — there are no servers, no telemetry, and no network requests.

---

## Project layout

```
editor.html   ← the entire application (open this)
README.md     ← this file
```

That's deliberately all there is. The single `editor.html` is the whole program.
