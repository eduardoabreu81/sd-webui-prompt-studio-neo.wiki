# Roadmap

## v0.1 *(in progress, not yet released)*
- Single extension with both engines ✅
- Unified settings section ✅
- Anima quality template + filename detection ✅
- 📌 Pin tags per checkpoint ✅
- Insert scaffold for Anima ✅
- Single CivitAI client and Prompt Studio metadata cache shared by both engines ✅
- Browser Neo integration as an optional, read-only metadata source ✅
- Forge-aware LoRA Filename/Alias insertion ✅
- Forge-owned extra-networks file catalog feeding both engines ✅
- Live Tag Colorizer (Stage 1) ✅

## v0.2 — Prompt Profiles & Anima Builder *(planned)*
- Prompt Profiles: Classic (default) / Anima / Ideogram — grammar and defaults per model, never touching your data
- Anima Prompt Builder: inline structured panel (quality, character blocks, `@artist`, environment) with tag autocompletion inside the builder fields
- Builder presets, import/export, auto-suggest when an Anima checkpoint is loaded

## v0.3 — Backend Follow-ups *(planned)*
- Replace the embedding preview fallback scan when Forge Neo exposes a stable embedding catalog before model load
- Evaluate wildcard indexing separately, preserving Dynamic Prompts paths and explicit refresh semantics

## vNext — Ideogram 4 Builder *(planned, after official Forge Neo support)*
- Visual bounding-box canvas builder generating the official Ideogram 4 JSON caption schema
- KJNodes-compatible import/export (reimplemented from the Apache-2.0 spec)

## Inherited plans from the original modules
- Secure storage for translation API credentials
- Updated Danbooru / e621 tag data; fuzzy matching; auto-switch tag list per model
