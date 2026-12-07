# AI Image Upscaler for Ecommerce for Claude Code

An AI image upscaler for ecommerce that runs inside Claude Code. Hand Claude up to four small or soft product photos and get each one back at twice the width and height, sharper, with the product left exactly as it was. Claude looks at every photo first, tells you which ones will gain from an upscale, quotes the price and waits for your yes. A Wireflow app runs Crystal Upscaler on each photo, and Claude checks every result against its source before saving it.

No Wireflow account? You still get a resolution checklist and steps to enlarge a photo by hand in a free editor.

| Giant cup in Naples, 2304x4096 | Noodle cup packshot, 1536x2048 |
|---|---|
| ![Upscaled photo of a house-sized purple noodle cup standing in a narrow Naples street](examples/giant-cup-naples-upscaled.jpg) | ![Upscaled packshot of a purple Slurple noodle cup with its foil lid peeled back](examples/noodle-cup-upscaled.jpg) |

Real outputs from our test run. Left: a 1152x2048 still of a giant noodle cup in Naples, upscaled to 2304x4096. Right: a 768x1024 packshot, upscaled to 1536x2048. More in [examples/EXAMPLES.md](examples/EXAMPLES.md).

## Try it

```text
Upscale these supplier photos for my Shopify store, they look blurry when zoomed:
https://example.com/lamp.jpg https://example.com/vase.jpg
```

Also triggered by: "make this product photo bigger", "increase the resolution of my listing images", "sharpen a low-res supplier photo", "batch upscale my catalog images".

## How to install

Claude Code plugin (all Wireflow skills plus the Wireflow connector):

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

Then run `/mcp`, choose `wireflow` and sign in.

Just this skill, with the skills CLI:

```bash
npx skills add wireflowINC/skills --skill ai-image-upscaler-for-ecommerce
```

Or copy `skills/ai-image-upscaler-for-ecommerce` into `~/.claude/skills/`. Without the plugin, connect Wireflow once with `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp` (in Claude.ai and Desktop, add that URL as a custom connector). Setup help: [Wireflow MCP docs](https://www.wireflow.ai/docs/mcp?ref=skill-ai-image-upscaler-for-ecommerce&utm_source=github&utm_medium=skill&utm_campaign=ai-image-upscaler-for-ecommerce).

## Works with

- **Claude Code**: the main target. Install the plugin or use the skills CLI.
- **Claude.ai and Claude Desktop**: add Wireflow as a custom connector. They have no shell to save files, so you get the image links instead.
- **Cursor, Codex and other agents that read `SKILL.md`**: the skills CLI can install it. The agent must be connected to the Wireflow MCP server to upscale; we have not tested those agents ourselves.

## What it costs

| Step | Credits |
|---|---|
| Photo checks, advice, quote | 0 |
| Each photo upscaled 2x | 6 in our test (photos of 0.8 to 2.4 megapixels) |
| A batch of four photos | 24 (our test batch charged 4 x 6) |

## Sent and fetched

- Your photo URLs go to Wireflow through the Wireflow MCP connector (`run_app`), on your account. A local photo is uploaded through the connector's upload link.
- Results download from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No API keys, no scripts, no other services.

## FAQ

### How much does an upscale cost?

6 Wireflow credits a photo in our test, so 24 for four. Wireflow's price list charges Crystal Upscaler by the megapixel, so a much larger photo may cost more. Claude shows the total and waits for your yes first.

### Do I need a Wireflow account?

Only for the upscale itself. It runs on your Wireflow account through the Wireflow MCP connector, which signs in with OAuth, so you never paste a key. Without it you still get the checklist and the manual steps.

### Which model does the upscaling?

Crystal Upscaler, set to 2x with creativity 0 inside a published Wireflow app. Creativity 0 means it sharpens and enlarges without redrawing the product or its label.

### Where do the files go?

To `./wireflow-outputs/<date>/` in your project, one JPEG per photo, numbered in the order you gave them. The report also lists the `cdn.wireflow.ai` links.

### Can it rescue a very blurry photo?

Partly. It cleans up softness and small JPEG blocks, but it cannot add detail the camera never caught. Claude tells you before the run which photos will gain little.

## Folder

- `SKILL.md`: the steps Claude follows.
- `reference/upscale-guide.md`: the resolution checklist and manual resize steps.
- `examples/`: real outputs and the run receipt.

Built on the [Wireflow AI workflow builder](https://www.wireflow.ai/ai-workflow-builder?ref=skill-ai-image-upscaler-for-ecommerce&utm_source=github&utm_medium=skill&utm_campaign=ai-image-upscaler-for-ecommerce). MIT licensed; upscales run on Wireflow with your credits.
