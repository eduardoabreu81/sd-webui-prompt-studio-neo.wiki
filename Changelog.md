# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/releases).

## v0.5.0 - Live Tag Colorizer: Syntax and Weights

- **The syntax is colored too** - weights, prompt editing, `BREAK` / `AND`, LoRAs, wildcards, variants and comments, each in its own color, and an unmatched bracket is underlined
- **Weights you can see** - the text is shaded by its final weight: warm above 1, cool below 1
- **Hires. fix prompts** - the colorizer now covers these boxes as well
- **The hint of an empty prompt box is back** - it disappeared while the colorizer was on
- **Right colors for your theme** - dark and light colors were swapped when the WebUI theme differed from the system theme

## v0.4.2 - Numbers Stay as You Typed Them

- **Prompt scheduling keeps your numbers** - `[cat:dog:5]` no longer turns into `[cat:dog:5.0]`. The WebUI reads `5` as step 5 but `5.0` as 500% of the steps, so the swap never happened. A number in a tag now only changes when you change it in the panel ([#2](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/issues/2), thanks to [@blazah99](https://github.com/blazah99))
- **A LoRA set to 0 stays at 0** - lowering a LoRA to 0 in the panel used to remove the number, and a LoRA without a number loads at full strength
- **LoRA weights with extra parameters** - for tags such as `<lora:name:0.8:lbw=FACE>`, the panel showed weight 1, and changing it added a second number at the end. It now reads and changes the right one
- **The last words you type always become tags** - clicking outside the prompt while the autocomplete list was open could leave them out of the panel until your next edit

## v0.4.1 - LoRA Popup Stays Clear of the Tag

- **The LoRA info popup no longer covers the tag** - with a LoRA that has many trigger words, the popup could open right on top of its tag or of the toolbar above it (weight, brackets, delete), so the tag could not be edited or deleted. It now keeps clear of both: it opens below the tag, or above when it only fits there, and when it fits on neither side it takes the larger one and the trigger words scroll inside the popup

## v0.4.0 - Video Previews and LoRA Manager Metadata

- **Video previews on the cards** - LoRAs with an `.mp4` or `.webm` preview (Forge Neo accepts them) now show a still frame from the middle of the video on the Extra Networks cards of the tag panel, and the info popup plays the video. Before, these cards fell back to the Civitai image or the placeholder. Thanks to [@jobobby04](https://github.com/jobobby04), whose frame extraction for Prompt All-in-One Neo this is based on
- **ComfyUI LoRA Manager metadata** - Prompt Studio reads the `.metadata.json` files that [ComfyUI LoRA Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) saves next to your models, without changing them. The info popup shows the model name and description you set there, and its base model and trigger words also reach trigger word insertion and the quality presets. Civitai Browser Neo metadata still comes first, and `.civitai.info` fills what is missing. Requested by [@jobobby04](https://github.com/jobobby04) in [Prompt All-in-One Neo #14](https://github.com/eduardoabreu81/sd-webui-prompt-all-in-one-neo/issues/14)

## v0.3.9 - LoRA Info Popup Fix

- **The LoRA info popup opens next to the LoRA** - when the page was scrolled, the popup you get by hovering a LoRA tag or card showed up out of place. It now opens right under the LoRA, or above it when there is no room below, and stays inside the window
- **Steady preview** - the preview in the popup has a fixed size, so a wide preview no longer stretches the popup and the popup no longer jumps when the image finishes loading
- **Trigger words easier to click** - the popup stays open while the mouse moves from the LoRA into it
- **LoRA card thumbnails fill the card** - in the Extra Networks tab of the tag panel
- Based on a fix in the fork by [@tenfour2525104](https://github.com/tenfour2525104), thanks!

## v0.3.8 - LoRAs From Every LoRA Folder

- **LoRAs from other folders keep their subfolder** - LoRAs in the folders of `--lora-dirs`, and the ones Forge Neo shares with ComfyUI or A1111 through `--forge-ref-comfy-home`, `--forge-ref-comfy-yaml` or `--forge-ref-a1111-home`, showed up in the autocomplete with the file name only, without the subfolder they are in. They now keep their path inside their own LoRA folder, as the ones in `models/Lora` do.
- **LoRA autocomplete works on reForge** - reForge keeps its LoRA folders as a list, and the extension found no LoRA there at all. It now reads reForge's own folder list, including the extra LoRA folders set in its settings.

## v0.3.7 - Colorizer Stays In Line

- **The colored prompt no longer drifts away from what you type** - with Windows display scaling (125% and similar), some prompts wrapped a word on a different line in the colored layer than in the real text box. From there on, lines looked like they had extra spaces at the end and edits in the middle of the prompt showed up away from the cursor. The colorizer now measures the text box exactly, so both layers wrap the same way.

## v0.3.6 - Autocomplete In img2img On reForge

- **Autocomplete in img2img on reForge (Gradio 6)** - tag suggestions now also show up in img2img's prompts, which reForge only builds when the tab is first opened; Forge Neo is unchanged

## v0.3.5 - reForge Support

- **Runs on reForge (Gradio 6)** - the tag panels show up under the prompts again, in txt2img and img2img (opened later); before, they ended up at the bottom of the page
- **Faster start on reForge and A1111** - the extension no longer makes the WebUI load a checkpoint while the extensions are being loaded
- **Colorizer settings on Gradio 6** - the wildcard color field no longer has its note squeezed beside the editor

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
- Fixed the Live Tag Colorizer keeping negative-prompt tags at full brightness when CFG Scale ≤ 1; the overlay now dims to match Forge's own `disabled` state on that textarea
- Surfaced the disabled state of tag autocompletion (gray status dot, console warning, terminal warning)
- Added Prompt Studio's own model metadata cache for SHA-256, base model, trigger words, and CivitAI IDs
- Reused Browser Neo `.json`, `.api_info.json`, and checkpoint hash data as optional read-only inputs; Prompt Studio never creates or mutates those files
- Stopped writing TAC-private `civitai_sha256` and `civitai_trained_words` fields; legacy values remain readable for migration
- Reused Forge Neo's native LoRA catalog for paths, aliases, and cached network hashes, with a filesystem fallback only when the host catalog is unavailable
- Removed repeated per-request LoRA directory scans from metadata, trigger-word, hash, and thumbnail endpoints
- Matched LoRA insertion to Forge Neo's configured Filename/Alias behavior
- Added `@` [artist completion](Feature-Tag-Autocompletion#artist-completion-via-) and optional Anima-aware artist prefixing
- Added the **Gelbooru tag list** (`gelbooru.csv`, 235.255 tags, 5,1 MB) with aliases and a matching colormap entry. Anima's model card recommends the Gelbooru spelling when a tag differs between the two sites: Gelbooru keeps `eyes_closed`, `sole_female`, `bellybutton` and `hair_past_waist` as distinct tags where Danbooru aliases them away, so they were previously unreachable from autocomplete. Generated by [`tools/build_gelbooru_tags.py`](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/blob/HEAD/tools/build_gelbooru_tags.py), which also keeps Gelbooru's `ambiguous` tags — the flag is set on `long_hair`, `black_hair`, `gloves` and much of the core vocabulary, so excluding them produces an unusable list
- Fixed a Gelbooru alias offering a different tag than the one typed: the upstream alias table lists pairs the site does not enforce, where both sides exist as separate tags. Searching `eyes_closed` returned `closed_eyes`, and `sole_female` — the 9th most used tag on Gelbooru — was answered with `1girl`. An alias that is itself a tag in the list is now dropped
- Fixed the typed `@` being dropped when inserting an Artist tag; enabling only the `@` trigger now gives Anima's `@artist` syntax without also needing "Always add `@`"
- Fixed the [Live Tag Colorizer](Feature-Live-Tag-Colorizer#the-leading--rule) painting every `@word` with the Artist color; `@` tags are now colored by their real category, so `@_@` reads as the general tag it is and an unrecognized name stays uncolored
- Replaced the two duplicate CivitAI API key fields with the single masked one; a key left by a pre-merge TagComplete install is still read from `config.json`
- Ported nested Dynamic Prompts YAML support and Forge Neo sibling-import fallbacks from TAC upstream
- Reduced checkpoint polling to a lightweight path check; metadata is resolved only when the selected model changes
- Fixed text after a colon being parsed as a tag weight; typing `subject: 1girl` no longer becomes `subject:1.0girl`. A weight is now only recognized when the number ends the tag, ignoring trailing brackets, so `(masterpiece:1.2)`, `[bad hands:0.8]` and `<lora:name:0.8>` keep working
- Removed the misleading "Old webui version or unrecognized model shape" warning printed on every load of a model without embedding support (Anima, Chroma, Qwen, Lumina, Wan…); embeddings are listed from the folder silently, and the SDXL refiner's embeddings and `.safetensors` files are now found
- Fixed the editor rewriting imported prompt text during prompt sync, which left a LoRA's activation text behind when its card was toggled off in Forge's Extra Networks; tag edits and blacklist filtering still write back to the prompt
- Fixed the autocomplete popup listing the wildcard files again after choosing one instead of the lines inside it: inputs triggered by the extension's own inserted text now run autocomplete immediately, while typing stays debounced

Full pre-merge histories (now legacy): [Prompt All-in-One module](Legacy-Prompt-All-in-One) · [Tag Autocomplete module](Legacy-TagComplete).
