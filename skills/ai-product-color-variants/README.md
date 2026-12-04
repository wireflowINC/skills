# AI Product Color Variants for Claude Code

| Sage green | Midnight navy | Butter yellow | Hi-vis safety yellow |
|---|---|---|---|
| ![Stoneware mug recolored sage green on white](examples/mug-sage-green.jpg) | ![The same mug recolored midnight navy on white](examples/mug-midnight-navy.jpg) | ![The same mug recolored butter yellow on white](examples/mug-butter-yellow.jpg) | ![The same mug in safety yellow with silver reflective bands](examples/mug-hi-vis-safety-yellow.jpg) |

*One photo of a terracotta mug in, four colorways out, one call. Made with this skill on 2 Dec 2026: Nano Banana Lite, 64 credits for all four. The input, receipt and honest notes are in [examples](examples/EXAMPLES.md).*

Skip the reshoot for every color. Give Claude one photo of your product and the colors you sell. The skill writes a short note for each color (name, hex, which parts change), quotes the credits and waits for your yes. A Wireflow app then edits your photo four times: same product, same angle, same light, same background, only the color is new. Claude puts each colorway next to your original and tells you what drifted before anything goes on a listing.

No Wireflow connection? You still get a photo checklist, four color notes written for your product and a recolor prompt for any image editor.

## Try it

```text
Here's our mug: https://example.com/mug-terracotta.jpg
We also sell it in sage, navy and butter yellow. Make the variant
images for Shopify, and show me a fourth color we could test.
```

Also triggered by: "colorway images", "recolor my product", "the same product in other colors", "swatch images for variants", "what would it look like in green".

## How to install

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

The plugin brings the Wireflow skills and the connector; run `/mcp` → `wireflow` → sign in.

Only this skill: `npx skills add wireflowINC/skills --skill ai-product-color-variants`, or copy `skills/ai-product-color-variants` into `~/.claude/skills/`, then add the connector with `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp` (Claude.ai and Desktop: custom connector, same URL).

## Works with

- **Claude Code**: where this skill is built to run. Install the plugin or use the skills CLI.
- **Claude.ai and Claude Desktop**: add Wireflow as a custom connector. Saving files needs a shell, so there you get the image links instead.
- **Cursor, Codex and other agents that read `SKILL.md`**: the skills CLI installs it there. Rendering needs that agent connected to the Wireflow MCP server; we have not tested those agents ourselves.

## Credits

| What | Credits |
|---|---|
| Photo check, color notes, quote | 0 |
| One run: four colorways of one product | 64 (16 per image, Nano Banana Lite, measured 2 Dec 2026) |
| The next four colors, or the next product | 64 more, after a yes |

Wireflow's Free plan lets you build and browse and includes a first image after setup; generating colorways needs a paid plan, from US$24 a month.

## What it will not do

- Change the shot: angle, light, background and framing stay as in your photo (and Claude flags it when they move).
- Redraw logos, labels or detailed prints. Plain colors, two-tone and simple stripes work best.
- Match a hex code exactly. Results come close; check them against a real sample before listing.
- Promise a color exists. A preview of a color you do not stock yet is a mockup, not a product photo.

## Data

- Your product photo URL and color notes go to Wireflow through the Wireflow MCP connector (`run_app`), as you.
- For a local photo, the connector can create an upload link (`create_upload_link`); the file goes to your Wireflow account.
- Images download from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No keys, scripts or other services.

## FAQ

### How much do four colorways cost?

One run makes four colorways of one product for 64 Wireflow credits, 16 per image with Nano Banana Lite (measured 2 Dec 2026). The photo check, color notes and quote are free, and nothing renders before your yes.

### Do I need a Wireflow account?

Yes, to render: a Wireflow account with credits, connected through the Wireflow MCP connector (OAuth sign-in, no API key). Without it you still get the checklist, four color notes and a recolor prompt.

### Which model does the recolor, and does the rest of the photo stay the same?

Nano Banana Lite, as an image edit with your photo as the reference, behind a fixed rule block that keeps shape, angle, light, background, finish and logos. In our test all four mugs kept the shape, shadow and white background; in the striped one the two silver bands came out in different greys. Claude checks every image and names misses like that.

### What size are the images, and where do the files go?

They follow the frame of your photo: 1024x1024 JPEGs from a square photo in our test. They are saved to `./wireflow-outputs/<date>/color-variants/`, with the CDN links in the report.

## In this folder

- `SKILL.md`: the procedure.
- `reference/recolor-brief.md`: photo checklist, color note template, a recolor prompt for any editor and a result checklist.
- `examples/`: the real run, four colorways with their color notes.

Built on the [Wireflow AI workflow builder](https://www.wireflow.ai/ai-workflow-builder?ref=skill-ai-product-color-variants&utm_source=github&utm_medium=skill&utm_campaign=ai-product-color-variants), with [node based image generation](https://www.wireflow.ai/node-based-image-generation?ref=skill-ai-product-color-variants&utm_source=github&utm_medium=skill&utm_campaign=ai-product-color-variants). MIT licensed; renders use your Wireflow credits.
