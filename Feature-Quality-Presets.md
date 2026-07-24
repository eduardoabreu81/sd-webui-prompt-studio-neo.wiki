# Quality Presets

Automatically suggests (or auto-inserts) the right quality tags — positive and negative — for whatever checkpoint is currently loaded, based on its model family.

**File:** `scripts/physton_prompt/get_quality_presets.py`.

## Detection order

For a given checkpoint filepath, resolution happens in this exact order — the first match wins:

1. **Exact filename match** against a user-defined 📌 Pin tag preset (`match_exact`)
2. **Shared metadata lookup** (SHA-256 → CivitAI `baseModel`, via the metadata backend shared with CivitAI Browser Neo integration) → if the resolved base model matches a user preset's `match_substr`, that preset wins
3. **Built-in template** for the resolved `baseModel`, if that family is enabled in Settings
4. **Filename substring match** against user presets (`match_substr`) — checked again in case there was no CivitAI answer at all
5. **Filename-token family detection** — currently only recognizes the token `anima` (matches `anima-base-v1.0`, not `animagine-xl`, since matching is token-based on `[^a-z0-9]+` splits, not substring)
6. No match → nothing is suggested

## Built-in templates

Each family has a research-backed positive/negative tag pair, independently toggleable and editable in Settings:

| Family | Positive prefix | Negative prefix |
|---|---|---|
| Pony | `score_9, score_8_up, score_7_up` | `score_1, score_2, score_3` |
| NoobAI | `masterpiece, best quality, newest, absurdres, highres` | `worst quality, old, early, low quality, lowres` |
| Illustrious | `masterpiece, best quality` | `worst quality, low quality, lowres` |
| SDXL 1.0 / Turbo / Lightning | `masterpiece, best quality` | `worst quality, low quality, lowres` |
| SD 1.5 / SD 2.1 | `masterpiece, best quality` | `worst quality, low quality, lowres` |
| Flux.1 D / S | *(none — natural-language captions preferred)* | *(none)* |
| Anima | `masterpiece, best quality, score_7, safe` | `worst quality, low quality, score_1, score_2, score_3, artist name` |

Sources for each tag set are cited inline in the code (CivitAI articles/model pages) — see the comment block above `BUILTIN_TEMPLATES` for the reasoning per family (e.g. Pony uses Derpibooru `score_*` tags, not Danbooru aesthetic tiers; NoobAI's tiers were explicitly mapped by its training team to dataset percentiles; Flux.1 was trained on prose captions so tag-style quality boosters have little effect).

Built-in template matches are **suggested, not auto-inserted** (`auto_insert: False`) — the user has to accept them.

## 📌 Pin tags

Per-checkpoint custom presets, matched by exact filename (`match_exact`) or substring (`match_substr`), for any model family. A pinned preset always wins over CivitAI/built-in detection. Each preset can be marked `auto_insert: True`, in which case its tags are prepended to the prompt automatically the moment the checkpoint change is detected — no confirmation needed.

## Checkpoint scanner

`scan_checkpoint()` resolves a checkpoint's SHA-256 and `base_model` through the shared metadata service (calculating the hash and hitting CivitAI if necessary), then caches the result in Prompt Studio's own metadata cache — never in Browser Neo's files. Older PAIO-era `checkpoint_cache` entries are read lazily as a migration fallback if the shared cache doesn't have an answer yet, but are never written to again.

## Anima insert scaffold

For the Anima family specifically, there's a dedicated "Insert scaffold" action on the template card that replaces the *entire* active tab's prompt with Anima's recommended structured key-value skeleton (matching the format its Qwen-3 text encoder expects) plus the official negative prompt, rather than just prepending quality tags.

## CivitAI API key

Stored in **Forge Settings → Prompt Studio Neo** — server-side WebUI settings, not browser `localStorage` — and resolved by the shared model metadata service used across Quality Presets, LoRA trigger words, and (optionally) CivitAI Browser Neo integration.
