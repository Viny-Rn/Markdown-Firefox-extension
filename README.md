# Markdown Studio (Firefox Extension) 📝↓

A minimalist, highly premium, and offline-capable Markdown editor packaged as a Mozilla Firefox Add-on (Manifest V3). Instead of overriding your default New Tab page, it launches cleanly in a new tab when you click the extension icon on your browser toolbar.

---

## Key Features

* **Multi-View Modes**: Seamlessly toggle between **Editor Focus**, **Live HTML Preview**, and **Split-Screen** layout views.
* **Curated Themes**: Switch instantly between four premium, custom-designed themes:
  * ☀️ **Light**: Warm paper hues for comfortable day writing.
  * 📖 **Sepia**: Soft, low-contrast book tones for a relaxed reading experience.
  * 🌙 **Dark**: Elegant dark slate tones.
  * ⬛ **OLED**: True pitch black for high-contrast screens and battery efficiency.
* **Auto-Save Status**: Tactile, real-time indicator that auto-saves your work locally to `chrome.storage.local` (mapped to `browser.storage.local` by Firefox) as you type.
* **Adjustable Typography**: Quickly scale the editor font size up or down with dynamic toolbar controls.
* **Drag & Drop Import**: Drag and drop any `.md` or `.txt` file directly into the editor to import its contents and filename immediately.
* **Rich Markdown Support**: Full CommonMark rendering, including styled tables, responsive images, custom code blocks, inline styling, and accented blockquotes.
* **Pro Exports & Printing**:
  * Save/download documents as raw `.md`.
  * Export structured articles to styled, self-contained `.html` files.
  * Print layouts optimized for A4 paper and PDF export.

---

## Installation & Developer Setup

To load this extension in Firefox locally for development and testing:

1. Download or clone this repository to your local machine.
2. Open Mozilla Firefox and navigate to: `about:debugging`
3. Click on **This Firefox** in the left sidebar.
4. Click the **Load Temporary Add-on...** button.
5. Navigate to the root directory of this project (`Markdown-Firefox-extension`) and select **any file** (e.g., `manifest.json`).
6. The extension is now loaded! You will see the **Markdown Studio** icon in the toolbar (or under the Extensions puzzle menu).
7. Click the icon to open your personal markdown workspace.

---

## Keyboard Shortcuts

Enhance your writing flow with built-in shortcuts:

| Action | Shortcut (Mac / Windows / Linux) |
| :--- | :--- |
| **Save Document (.md)** | `Cmd / Ctrl + S` |
| **Export HTML** | `Cmd / Ctrl + E` |
| **Print / Save to PDF** | `Cmd / Ctrl + P` |
| **Switch to Editor View** | `Cmd / Ctrl + 1` |
| **Switch to Preview View** | `Cmd / Ctrl + 2` |
| **Switch to Split View** | `Cmd / Ctrl + 3` |
| **Toggle Help Panel** | `Cmd / Ctrl + /` |
| **Format Bold** | `Cmd / Ctrl + B` |
| **Format Italic** | `Cmd / Ctrl + I` |
| **Insert Link** | `Cmd / Ctrl + K` |
| **Format Inline Code** | `Cmd / Ctrl + \`` |

---

## File Structure

```bash
Markdown-Firefox-extension/
├── manifest.json      # Extension metadata, permissions, and background script configuration for Firefox
├── background.js     # Background script listening for toolbar action click events
├── editor.html       # The main Markdown Studio HTML workspace structure
├── style.css         # Styling system for variable themes, editor, & parsed markdown
├── app.js            # Core application state, event routing, and export handlers
├── lib/
│   └── marked.min.js # Local parser library for Manifest V3 CSP offline safety
└── icons/
    ├── icon16.png    # Extension toolbar icon
    ├── icon48.png    # Extension dashboard icon
    └── icon128.png   # Extension store icon
```

---

## Technical Highlights (Manifest V3 Compatibility)

* **Local Offline Compilation**: Complies with Manifest V3 Content Security Policies by running markdown parsing through local script files, completely avoiding external CDN dependencies.
* **Storage Reliability**: Automatically falls back to standard `localStorage` if run outside the browser extension sandbox (useful for standalone browser testing and design iterations).
* **Firefox-Specific Settings**: Explicitly registers the background logic as a non-persistent background script (`scripts` array) instead of a Service Worker to maximize compatibility across Firefox releases, and specifies a stable Gecko ID in `browser_specific_settings`.
