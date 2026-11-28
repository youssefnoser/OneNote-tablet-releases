# OneNote Tablet Releases

Non-root patched builds of Microsoft OneNote for Android tablets.

These are pre-patched APK bundles — no root, no LSPosed, no Magisk needed. Just uninstall the Play Store version and install the patched splits.

---

## What's Changed

### UI & Layout
- **Adaptive Sidebar** — collapsible notebook/section/page sidebar redesigned for tablet landscape
- **Tablet Styling** — refined spacing, row highlights, and pane surfaces tuned for large screens
- **Floating Ribbon** — draggable, repositionable ink toolbar that stays out of the canvas
- **App Bar Visibility** — auto-hide top bar while drawing for a cleaner canvas
- **Toolbar Colors** — adjusted toolbar tints to match OneNote's design language

### Ink & Stylus
- **Ink Picker** — custom color picker with hue strip, saturation/value 2D pad, hex input, and visual stroke-size dots
- **Pen Presets** — save and reorder favorite pen/highlighter configs; hold-and-drag to rearrange
- **Pen Artwork** — refined pen stroke rendering
- **Canvas Input** — improved touch/stylus event handling with motion buffering
- **Stylus Only** — optional mode to reject finger drawing, palm-only for navigation
- **Lasso Drag** — better lasso selection and drag-to-move for ink strokes

### Sidebar & Navigation
- **Sidebar Rows** — redesigned notebook/section/page row layout
- **Sidebar Edits** — inline rename, reorder, and delete for sections/pages
- **Rename Dialog** — Material-style rename dialog for notebooks and sections
- **Note Sync Status** — per-section sync state indicator

### Other
- **Printout Resolution** — higher-resolution printout image insertion
- **Workspace Settings** — settings panel (three-dot menu) for toggling features
- **Frosted Panel** — translucent background panels

---

## Installation

1. **Uninstall** the Play Store version of OneNote (required because the signing key differs):
   ```
   adb uninstall com.microsoft.office.onenote
   ```
2. **Download** the zip from [Releases](https://github.com/youssefnoser/OneNote-tablet-releases/releases)
3. **Extract** and install all APKs:
   ```
   adb install-multiple base.apk split_config.ar.apk split_config.en.apk split_config.xxhdpi.apk
   ```
4. Open OneNote and sign in with your Microsoft account (uses embedded WebView sign-in).

> **Note:** Corporate/Intune-managed accounts that enforce App Protection Policy will not work with re-signed APKs.

---

## Limitations

- You must sign in inside OneNote's embedded WebView (SSO token sharing with other Microsoft apps won't work since the signing key differs).
- Intune-managed corporate accounts are not supported.
- When Microsoft releases a new OneNote build, the patched APK needs to be regenerated.

---

## Base OneNote Version

Build `1807431211` — patched against stock split APKs from Google Play.
