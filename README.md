# Kami Typora Theme

Kami is a Typora theme built around warm parchment, ink-blue accents, serif-led hierarchy, and quiet editorial rhythm.

## Install

1. Open Typora.
2. Go to `Preferences` -> `Appearance` -> `Open Theme Folder`.
3. Copy `kami.css` into that folder.
4. Restart Typora.
5. Choose `Themes` -> `Kami`.

The filename is lowercase and has no spaces so Typora can convert it into the `Kami` menu label.

## Files

- `kami.css`: the Typora theme.
- `sample.md`: a quick Markdown document for checking headings, tables, code, quotes, lists, images, and print export.

## Design Notes

- Background: parchment `#f5f4ed`, never pure white.
- Accent: ink blue `#1b365d`, used sparingly for links, heading bars, list markers, and active UI state.
- Typography: Charter/Georgia for English, with CJK serif fallbacks for Chinese and Japanese.
- Typora compatibility: base theme variables live in `:root`, document typography is scoped under `#write`, base size is set on `html`, and print behavior is isolated in `@media print`.

Official Typora custom-theme guide: https://theme.typora.io/doc/Write-Custom-Theme/

## Local Check

Open `sample.md` in Typora after installing the theme. Then check:

- Headings keep a clear serif hierarchy.
- Sidebar and active-file state remain readable.
- Markdown meta characters are visible but subdued while editing.
- Code fences and source mode use the same warm dark surface.
- Exported PDF keeps the parchment background and avoids page breaks inside tables and code blocks.
