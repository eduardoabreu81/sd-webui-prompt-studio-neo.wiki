# Live Tag Colorizer *(Stage 1)*

A read-only overlay that colorizes the text inside the native Forge Neo prompt/negative-prompt textareas by tag type, live as you type. It never writes to the textarea and never dispatches synthetic `input`/`change` events — it just draws colored text behind a transparent one, so copy/paste, undo, and every other native Gradio behavior keep working exactly as before.

**Status:** off by default. Enable **Live Tag Colorizer** in **Settings → Prompt Studio Neo**, then restart or reload the UI.

**Files:** `scripts/prompt_colorizer.py` (settings + PAIO color endpoint) · `javascript/promptColorizer.js` (tokenizer, overlay, rendering).

## How coloring is decided

For each token in the prompt, in priority order:

1. **`<lora:…>` / `<lyco:…>` / `<hypernet:…>`** → TAC's own `--lora-color` CSS variable
2. **`<embedding:…>`** or a bare word matching a known embedding name → TAC's `--embedding-v1-color`
3. **`__wildcard__`** → a dedicated color pair, user-configurable (`psn_colorizer_wildcard_color`)
4. **A leading `@`** (only if the "Anima artist marker" setting is on) → the tag's own category color, looked up in the loaded tag list ([details](#the-leading--rule))
5. **A plain tag matching a PAIO `group_tags` group** → that group's own color, fetched read-only from the backend
6. **A plain tag matching a known Danbooru type** (from TAC's already-loaded tag list) → TAC's own colormap color for that type
7. No match → left uncolored (rendered in the textarea's normal text color)

Nothing is colored twice — the first rule that matches wins, so a LoRA name that also happens to be a PAIO-grouped tag still gets the LoRA color, not the group color.

### The leading `@` rule

Anima checkpoints write artists as `@artist_name`, but a `@` is a convention, not proof — so the token is colored by the category it actually has in the loaded tag list, not by assuming Artist:

1. The **full token** is looked up first, because a few real tags carry the `@` in the name itself — `@_@` is a general tag (35k posts), `@shun` and `@est@` are artists
2. Then the name **without the prefix**, which is the normal `@artist` case
3. A name in no loaded list is **left uncolored**

So the artist color means "this is an artist in your tag list". `@_@` renders as the general tag it is, `@hatsune_miku` as a character, and a typo or an artist missing from your CSV gets no color rather than a misleading red. Set **Anima artist marker** to Off to skip the rule entirely and treat `@word` as an ordinary token.

### Where the colors come from

- **PAIO colors**: the backend (`prompt_colorizer.py`) parses `group_tags/*.yaml` (same file PAIO's own "Suggested tag groups" feature reads, `custom.yaml` overriding `default.yaml`), extracts each group's declared color, and serves `{tag: [darkThemeColor, lightThemeColor]}` at `GET /prompt-studio-neo/paio-colors`. The frontend fetches this once on load. Light-theme colors are computed automatically — the backend darkens the raw color step by step until it reaches roughly 4.5:1 contrast against white (WCAG AA body-text threshold).
- **Danbooru / embedding / LoRA colors**: nothing new — the colorizer reuses whatever is already configured in TAC's existing `tac_colormap` setting and CSS variables, so if you've customized those, the colorizer matches them automatically.
- **Wildcard color**: the only color this feature adds on its own. Configurable in Settings as a JSON `[darkThemeColor, lightThemeColor]` pair (default `["#e6b422", "#8a6300"]`), since TAC has no native color for wildcards.

### Theme detection

There's no reliable "is this Forge in dark mode" flag, so the colorizer reads the actual computed background color of `<body>`/`<html>` and picks the dark- or light-theme half of each color pair based on luminance. This means it also works correctly with custom CSS themes, not just Forge's built-in light/dark toggle.

## Settings

| Option | Default | Effect |
|---|---|---|
| `psn_colorizer_enabled` | Off | Master switch. Requires a UI reload after toggling. |
| `psn_colorizer_anima_at` | Always | Resolve a leading `@` as Anima's artist marker, coloring the tag by its real category ([how](#the-leading--rule)). Set to Off to disable. |
| `psn_colorizer_wildcard_color` | `["#e6b422", "#8a6300"]` | `[darkThemeColor, lightThemeColor]` JSON pair for `__wildcard__` tokens. |

## Coverage

Attaches to the four core prompt boxes: `txt2img_prompt`, `txt2img_neg_prompt`, `img2img_prompt`, `img2img_neg_prompt`. Third-party integrations (ADetailer, Tiled Diffusion, etc.) are not covered by Stage 1.

## Reliability details

- **Tokenizer**: a regex-based scanner where `<…>` tokens can't contain another `<` or a newline — this specifically prevents an unpaired `<` earlier in the prompt (e.g. the `<3` emoticon, or a second LoRA tag still being typed) from swallowing a later, real `<lora:…>` tag. `<` and `>` are excluded from the "punctuation" character class too, so a weighted LoRA like `(<lora:x:1>:1.2)` still colorizes correctly.
- **Watchdog**: a lightweight 500ms interval (only runs while the feature is enabled) re-attaches the overlay if Gradio replaces a textarea node or drops the backdrop element, and resyncs the rendered text if the textarea's value changed without a real `input` event — which happens when PAIO rewrites the prompt programmatically, or when the browser fills in a value via an autofill/undo path that skips events.
- **Lazy Danbooru map**: the plain-tag → Danbooru-type lookup is rebuilt whenever TAC's `allTags` array grows, since TAC itself loads the full tag CSV lazily (only after the user's first autocomplete interaction), not at page load.
- **Progressive reveal**: the real textarea's text is only hidden (`color: transparent`, `-webkit-text-fill-color: transparent`) after the overlay successfully attaches, so a failed attach never leaves the user staring at invisible text. `caret-color` is explicitly set to a visible color since it would otherwise inherit the transparent text color.

## Design history

This started as a much larger prototype (per-category color pickers sourced from a dedicated tag→category map, comma-gated "only color finished tags" timing, coverage extended to ADetailer/Tiled Diffusion) built and validated as a standalone Gradio mockup first. That version shipped once, then was fully rewritten as "Stage 1" — the current, much simpler data-driven design documented above, which reuses TAC's and PAIO's existing color data instead of maintaining its own category system. If you're looking at old design notes or screenshots that mention 15 individual color pickers or a "Body Parts" category, those describe the earlier version, not what's in the extension today.
