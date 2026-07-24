# Tag Autocompletion

The autocompletion engine inherited from [DominikDoom](https://github.com/DominikDoom)'s a1111-sd-webui-tagcomplete (TAC), with Neo-specific performance and UX work layered on top (marked ⭐).

## Core

- **Instant suggestions** as you type, sourced from Danbooru, e621, or a merged list — see [Tag Lists](Tag-Lists) for the available files and switching between them
- **Keyboard navigation** — arrow keys, Tab, Enter, Escape, all remappable
- **Tag color coding** by category, with post count shown for relevance
- **Alias and translation search** — find a tag by an alternate name or its translated term
- **Wildcards** — `__` triggers autocomplete with nested folders and YAML (UMI) support
- **Chants** — `<c:` triggers prompt-preset completion for longer phrase templates

## Neo additions ⭐

- **Indexed search** — a built-in prefix index makes filtering near-instant even on very large tag lists (100k+ entries)
- **Frequency sorting** — tags you actually use climb to the top of suggestions over time
- **Multi-word tag search** — typing any word inside a multi-word tag matches it, e.g. `towards` finds `walking_towards_viewer`
- **Artist completion via `@`** — filters suggestions down to Danbooru Artist-category tags only; can optionally auto-insert the `@` prefix for Anima checkpoints (shared setting with the [Live Tag Colorizer](Feature-Live-Tag-Colorizer)'s artist-marker recognition)
- **Smooth on mobile** — typing and deleting stay responsive on phones/tablets, where the original extension could stutter on large tag lists
- **Status indicator** — a toolbar dot shows loading (orange), ready (green), error (red), or disabled (gray), so a broken tag file doesn't fail silently
