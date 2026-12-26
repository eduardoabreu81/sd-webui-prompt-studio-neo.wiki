# Prompt Studio Neo — Wiki

The all-in-one prompt workstation for [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo): an interactive tag-chip prompt editor with translation, history, favorites, and quality presets, plus Danbooru/e621 tag autocompletion with LoRA trigger word injection.

This wiki holds the **detailed** version of each feature — the README stays focused on a quick tour and setup; this is where the "how it actually works" lives.

> [!Important]
> This is a unified fork of two upstream extensions, maintained exclusively for Forge Neo. If you are not running Forge Neo, use the originals instead: [sd-webui-prompt-all-in-one](https://github.com/Physton/sd-webui-prompt-all-in-one) · [a1111-sd-webui-tagcomplete](https://github.com/DominikDoom/a1111-sd-webui-tagcomplete).

## Start here

- [Installation](Installation) — how to install and what replaces what
- [Changelog](Changelog) — what shipped
- [Demo](Demo) — GIFs of the editor in action

## Features

| Page | What it covers |
|---|---|
| [Prompt Editing](Feature-Prompt-Editing) | Tag-chip interface, drag reorder, weight adjustment, BREAK/AND |
| [Translation](Feature-Translation) | Auto-translate, batch translation, offline mBART-50 |
| [History & Favorites](Feature-History-Favorites) | Automatic history, favorites, export/import |
| [Tag Autocompletion](Feature-Tag-Autocompletion) | Indexed search, frequency sorting, artist completion |
| [Live Tag Colorizer](Feature-Live-Tag-Colorizer) | Colors the prompt as you type: tags, LoRAs, weights, wildcards, prompt editing and comments |
| [Extra Networks](Feature-Extra-Networks) | LoRA/LyCORIS/TI detection, trigger word injection |
| [ChatGPT Integration](Feature-ChatGPT-Integration) | Generate prompts from plain language |
| [Quality Presets](Feature-Quality-Presets) | Model-family detection, pin tags, Anima scaffold |
| [Format & Settings](Feature-Format-Settings) | Prompt formatting, blacklist, hotkeys, themes |

## Reference

- [Language Support](Language-Support)
- [Translation APIs](Translation-APIs)
- [Tag Lists](Tag-Lists)
- [Credits](Credits)

## Legacy (pre-merge)

Prompt Studio Neo merges two previously separate extensions. Their standalone histories, before the v0.1 merge, are archived here for reference:

- [Prompt All-in-One history](Legacy-Prompt-All-in-One)
- [TagComplete history](Legacy-TagComplete)

---

Repo: [sd-webui-prompt-studio-neo](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo) · Issues: [Report Bug](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/issues) · [Discussions](https://github.com/eduardoabreu81/sd-webui-prompt-studio-neo/discussions)
