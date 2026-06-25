# Kami Theme Sample

Good content deserves good paper. This sample checks the core Markdown surfaces Typora renders while writing: headings, paragraphs, links, lists, tables, quotes, code, tasks, and print export.

## Editorial Rhythm

Kami uses a warm parchment canvas and a single ink-blue accent. The body should feel calm and readable, while section headings carry just enough structure to help a long note scan quickly.

### Inline Marks

Use **strong text** for emphasis without heavy bold. Use *emphasis* sparingly; this theme keeps it upright to preserve the editorial tone. Inline `code` should read as a label, not as a loud badge. A ==highlight== stays quiet.

Read the official Typora theme guide at <https://theme.typora.io/doc/Write-Custom-Theme/>.

## Lists

- Native bullets keep the page from looking overdesigned.
- The marker color quietly ties lists back to the ink-blue accent.
- Body copy stays in the warm neutral scale.

1. Ordered lists carry sequence.
2. The marker weight is restrained.
3. Long items should wrap with comfortable line height and no layout shift.

- [x] Theme variables are defined in `:root`.
- [x] Base font size is set on `html`.
- [ ] Install in Typora and inspect live editing behavior.

## Quote

> The theme should make Markdown feel like a finished page while still behaving like an editor.

## Table

| Surface | Selector | Intent |
| --- | --- | --- |
| Writing area | `#write` | Keep document styles away from Typora controls |
| Headings | `#write h1` through `#write h6` | Use semantic Markdown output tags |
| Code fences | `pre.md-fences` | Match Typora's CodeMirror-backed rendering |
| Print export | `@media print` | Preserve color and avoid broken blocks |

## Code Fence

```css
:root {
  --bg-color: #f5f4ed;
  --primary-color: #1b365d;
}

#write h2 {
  border-left: 4px solid var(--primary-color);
}
```

## Closing Rule

Use the horizontal rule as a quiet pause, not decoration.

---

The final page should still feel useful in source mode, focus mode, and exported PDF.
