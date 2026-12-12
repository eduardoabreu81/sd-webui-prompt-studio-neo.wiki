# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/releases).

## v0.3.4 - Forge Neo's New Presets

- **LoRA filter and Anima prefix follow the UI preset again** - on a Forge Neo with the [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680), the preset list shows names such as *Z-Image-Turbo* instead of *zit*, which turned the autocomplete's architecture filter off and the Anima artist prefix to its fallback; both now read the preset's model, presets of your own from the **Preset Editor** included

## v0.3.3 - Every LoRA Badge Names Its Architecture

- **The LoRA badge always names its architecture** - with the architecture filter on, every LoRA reads "Lora · <architecture>" (or "· unknown"), also the ones that match the preset, which used to show a bare "Lora"
- **Iris 3B, LTX-2.x and SenseNova-U1.6 LoRAs recognised**, and Iris-Z (FLUX.2 [klein] 9B) accepts klein LoRAs
- **LoRAs saved with bare `lora_down` / `lora_up` keys are read**, such as Iris's turbo LoRA. Cached results are recomputed once

## v0.3.2 - Clicking a Suggestion While Editing a Tag

- **A click on a suggestion always inserts it** - editing a tag already in the prompt (for example erasing the end of `hand on own chest` to pick another one) could leave a list you could see but not click
- **Multi-word tags replace every word you typed** - `hand on own ch` now completes to `hand on own cheek`, instead of `hand hand on own cheek`

## v0.3.1 - Suggestions That Keep Up and Long Tags That Stay in Their Box

- **The suggestion list follows your typing** - a slow search for the first letter no longer replaces the newer list, sticks on its tags or closes the list halfway through a tag; only the latest search can change the list
- **Works with Forge Neo's "Delay before a prompt edit is sent to Gradio"** - the list updates with every key even with the delay turned up, so you keep smooth typing and an up-to-date list
- **Clicking a suggestion keeps the prompt focused** - a click held a little longer, or dragging the list's scrollbar, no longer closes the list before the tag is added
- **Tags that start with a symbol are found** - such as Anima's `@artist` tags
- **Long tags stay inside their box after the page loads** - a long tag, such as a paragraph wrapped in weight brackets, restored with the page no longer spills over the panel
- **Firefox fix option repaired** - its stylesheet is compiled again, and a long tag on one line ends in "…" inside its box

## v0.3.0 - Smarter Suggestions and Extra Networks Previews

- **Tags already in the prompt** are dimmed in the suggestions, and choosing one selects the existing tag instead of adding a duplicate
- **Prompt formatter** (Off / Manual with Alt+Shift+F / Automatic on blur): trims the prompt and drops empty tags, following the editor's own formatting choices so the two never undo each other
- **Multi-word tags typed with spaces** - "long hai" suggests `long_hair`, and faster sorting by usage
- **Extra Networks panel thumbnails** - small cached previews instead of full-size images, and a fallback through the local preview, Civitai and a placeholder so a card never shows a broken image
- **The LoRA alias Forge inserts** into the prompt is recognised, and typed prompts follow the formatting settings again

## v0.2.0 - LoRA Suggestions by Architecture

- **LoRA suggestions follow the UI preset's architecture** - matching LoRAs first (or only them), read from each file's header
- **"Recent, then frequent"** usage sorting and a **"Name (ignore folders)"** sort order
- **Anima's `@` artist prefix decided by the UI preset**, Gelbooru tag lists included, and setting changes applied without restarting Forge Neo

## v0.1.0 - First release of the unified extension

- Merged `sd-webui-prompt-all-in-one-neo` (v0.3.3) and `sd-webui-tagcomplete-neo` (v0.2.1) into one repository, preserving both git histories
- Unified `install.py`, combined MIT license notices, single `Settings → Prompt Studio Neo` section (option keys unchanged — saved values survive the migration)
- Added `Anima` to the [Quality Presets](Feature-Quality-Presets) built-in templates (official README tags: `masterpiece, best quality, score_7, safe` / `worst quality, low quality, score_1, score_2, score_3, artist name`)
- Added token-based filename family detection as a CivitAI fallback for Quality Presets
- Added **📌 Pin tags** — per-checkpoint custom presets via exact filename match, pre-filled from the detected family template, editable, with optional auto-insert
- Added **Insert scaffold** to the Anima template card — replaces the active tab's prompt with the structured skeleton and the official negative
- Added the optional **[Live Tag Colorizer](Feature-Live-Tag-Colorizer)** for the native Forge prompt boxes
- Surfaced the disabled state of tag autocompletion (gray status dot, console warning, terminal warning)
- Added Prompt Studio's own model metadata cache for SHA-256, base model, trigger words, and CivitAI IDs
- Reused Browser Neo `.json`, `.api_info.json`, and checkpoint hash data as optional read-only inputs; Prompt Studio never creates or mutates those files
- Stopped writing TAC-private `civitai_sha256` and `civitai_trained_words` fields; legacy values remain readable for migration
- Reused Forge Neo's native LoRA catalog for paths, aliases, and cached network hashes, with a filesystem fallback only when the host catalog is unavailable
- Removed repeated per-request LoRA directory scans from metadata, trigger-word, hash, and thumbnail endpoints
- Matched LoRA insertion to Forge Neo's configured Filename/Alias behavior
- Added `@` [artist completion](Feature-Tag-Autocompletion#artist-completion-via-) and optional Anima-aware artist prefixing
- Fixed the [Live Tag Colorizer](Feature-Live-Tag-Colorizer#the-leading--rule) painting every `@word` with the Artist color; `@` tags are now colored by their real category, so `@_@` reads as the general tag it is and an unknown name stays uncolored
- Fixed the typed `@` being dropped when inserting an Artist tag — `@ebi` + `ebifurya` produced `ebifurya` unless "Always add `@`" was on or the checkpoint was Anima, so enabling only the `@` trigger gave working search with a broken insertion
- Replaced the two duplicate CivitAI API key fields with the single masked one; a key left by a pre-merge TagComplete install is still read from `config.json` so upgrades don't lose it
- Ported nested Dynamic Prompts YAML support and Forge Neo sibling-import fallbacks from TAC upstream
- Reduced checkpoint polling to a lightweight path check; metadata is resolved only when the selected model changes
- Removed the misleading "Old webui version or unrecognized model shape" warning printed on every load of a model without embedding support (Anima, Chroma, Qwen, Lumina, Wan…); embeddings are listed from the folder silently, and the SDXL refiner's embeddings and `.safetensors` files are now found

Full pre-merge histories (now legacy): [Prompt All-in-One module](Legacy-Prompt-All-in-One) · [Tag Autocomplete module](Legacy-TagComplete).
