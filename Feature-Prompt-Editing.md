# Prompt Editing

The core tag-chip editor, inherited from [Physton](https://github.com/Physton)'s sd-webui-prompt-all-in-one (PAIO), with a few Neo-specific additions (marked ⭐).

## Tag-chip interface

Every comma-separated segment of the prompt renders as an individual styled chip instead of raw text, with a bilingual (source ↔ translated) comparison shown per chip when translation is active.

- **Drag to reorder** — grab and drop a chip to move it, no retyping
- **Disable/enable** a tag without deleting it (struck-through, excluded from generation, kept in the prompt for later)
- **One-click delete** per tag, or box-select several and delete them together

## Weight adjustment

- Increase/decrease a tag's weight with `(` `)` brackets directly, with a configurable step size
- **NovelAI symbol mode** switches the weight notation between `()` (A1111-style) and `{}` (NovelAI-style)
- ⭐ **Numbers stay as you typed them** - prompt scheduling such as `[cat:dog:5]` is never rewritten; a number only changes when you change it in the panel

## BREAK / AND ⭐

Attention-boundary keywords (`BREAK`, `AND`) render as full-width visual dividers between chip groups instead of just another chip, making prompt structure easier to scan. A **Prompt Format** toggle controls this behavior.

## Suggested tag groups

One-click keyword addition from curated category tabs (Person, Apparel, Scene, Camera, …), sourced from `group_tags/*.yaml` — the same data source the [Live Tag Colorizer](Feature-Live-Tag-Colorizer) reads for its PAIO-group coloring. Customize the groups by editing `group_tags/custom.yaml` (overrides `default.yaml` entirely when non-empty).
