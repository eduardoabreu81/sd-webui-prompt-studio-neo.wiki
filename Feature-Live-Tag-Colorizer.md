# Live Tag Colorizer

Colors the native prompt boxes as you type: tags by category, LoRAs, embeddings, wildcards, weights, prompt editing, variants and comments. A read-only layer sits behind each box and draws the colored text; the layer never writes to the box, so typing, undo, copy and paste and autocomplete stay as they were.

**Status:** off by default. Turn on **Live Tag Colorizer** in **Settings → Prompt Studio Neo**.

**Files:** `scripts/prompt_colorizer.py` (settings and tag group colors) · `javascript/phnParser.js` (reads the prompt) · `javascript/promptHighlight.js` (draws the colors). The two JavaScript files are the ones of [Prompt Highlight](https://github.com/eduardoabreu81/sd-prompt-highlight), the extension that has only the colors.

## What gets colored

| In the prompt | Example |
|---|---|
| Weight | `(golden hour light:1.3)`, `(soft rim light)`, `[blurry crowd]` |
| Prompt editing and alternation | `[oak forest:snowy peaks:0.5]`, `[red\|blue]` |
| Keywords | `BREAK`, `AND` |
| Extra networks | `<lora:watercolor_style:0.8>`, with the name and the number in their own colors |
| Wildcards | `__hair_style__` |
| Variants | `{2$$silk\|velvet\|0.5::linen}` |
| Comments | `# text`, `// text`, `/* text */` |
| Unmatched bracket | `((glowing lanterns:1.8), paper boats` |

The shade behind the text follows the weight the WebUI will use, nested brackets included: warm above 1, cool below 1, and stronger the further it is from 1. Weights and comments follow the rules of Forge Neo, including its **Emphasis Mode** and prompt comments settings. On reForge, a `/* */` comment only works at the start of a line.

## Tag colors

For the text of each tag, the first rule that matches wins:

1. **A tag in a group of the tag panel** (`group_tags`) takes the color of that group
2. **An embedding name** takes the embedding color of the autocomplete
3. **A tag in the loaded tag list** takes the color of its category in the TAC color map (`tac_colormap`)
4. **A leading `@`** is looked up without the prefix (see below)
5. No match: the normal text color

The tag list is loaded the first time the autocomplete is used, so tags may stay uncolored until then.

### The leading `@` rule

Anima checkpoints write artists as `@artist_name`, but a `@` is a convention, not proof, so the tag is colored by the category it really has in the loaded tag list:

1. The **full name** is looked up first, because a few real tags carry the `@` in the name itself, such as `@_@`
2. Then the name **without the prefix**, which is the normal `@artist` case
3. A name in no loaded list is **left uncolored**

So the artist color means "this is an artist in your tag list". Set the option to Off to skip the lookup without the prefix.

### Where the group colors come from

The backend reads `group_tags/*.yaml`, the same files as the suggested tag groups of the panel (`custom.yaml` overrides `default.yaml`), and serves each tag with a pair of colors at `GET /prompt-studio-neo/paio-colors`. The color for the light theme is darkened until it reads well on white.

## Settings

| Option | Default | Effect |
|---|---|---|
| Live Tag Colorizer (`psn_colorizer_enabled`) | Off | Turns the colors on or off |
| Color the syntax (`psn_colorizer_syntax`) | On | Colors for everything in the table above |
| Shade the text by its weight (`psn_colorizer_weights`) | On | The warm and cool shades |
| Treat a leading @ as an artist (`psn_colorizer_anima_at`) | Always | [The leading `@` rule](#the-leading--rule) |
| Wildcard color (`psn_colorizer_wildcard_color`) | `["#e6b422", "#8a6300"]` | A pair of colors, for the dark and the light theme |
| Other colors (`psn_colorizer_colors`) | empty | Your own colors, see below |

Changes show up as soon as you click **Apply settings**.

### Other colors

List only the ones you want to change. Each takes one color, or a pair for the dark and light themes:

```json
{
  "keyword": "#ff5fa2",
  "number": ["#ffab70", "#a84300"]
}
```

Names: `bracket`, `number`, `edit`, `keyword`, `net`, `netname`, `wildcard`, `variant`, `comment`, `error`.

## Coverage

Prompt and negative prompt of txt2img, img2img and Hires. fix. Prompt boxes of other extensions, such as ADetailer, are not covered.

## With other extensions

[Prompt Highlight](https://github.com/eduardoabreu81/sd-prompt-highlight) and [TagComplete Neo](https://github.com/eduardoabreu81/sd-webui-tagcomplete-neo) have the same colors. With more than one installed and turned on, only one colors the boxes, and its settings are the ones used, in this order: Prompt Highlight, Prompt Studio Neo, TagComplete Neo.
