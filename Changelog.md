# Changelog

## v0.1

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
