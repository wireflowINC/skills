# AI Pitch Deck Visuals for Claude Code

| Cover | Problem |
|---|---|
| ![Muddy hiking boots on a wooden cabin bench below a sunlit window](examples/trail-pitch-1-cover.jpg) | ![Young man looking lost in front of tall warehouse shelves of outdoor gear](examples/trail-pitch-2-problem.jpg) |
| **Product** | **Closing** |
| ![Shop assistant and a young hiker smiling over a trail map in a wooden cabin](examples/trail-pitch-3-product.jpg) | ![Hikers unpacking gear beside cars in a gravel trailhead car park at sunrise](examples/trail-pitch-4-closing.jpg) |

*One run: four 16:9 slide visuals for an agency pitch to an outdoor gear retailer. Made with this skill on 4 Nov 2026: Seedream 5 Lite, 43 credits. Inputs, receipt and honest notes in [examples](examples/EXAMPLES.md).*

This skill makes AI pitch deck visuals for a client or investor deck. Give Claude your outline and brand look. Claude writes three short inputs and quotes the credits. After your yes, one Wireflow app run draws four matching 16:9 images: a cover, a problem slide, a product slide and a closing slide. There is no text in the art, and the left side of each image stays clear for your titles in Keynote, PowerPoint, Google Slides or Figma.

No Wireflow connection? Claude still writes the four slide prompts for a designer or any image tool.

## Try it

```text
Make slide visuals for our pitch to Alder Trail, an outdoor gear shop chain.
Cover: our idea, Weekends Start Here. Problem: young city people feel lost
in big gear shops. Product: in-store trail starter sessions. Closing: a full
trailhead car park on a Saturday. Bright natural photo, forest green and orange.
```

Also triggered by: "images for my investor deck", "slide backgrounds for a client pitch", "deck imagery in our brand colours", "visuals for a new business presentation".

## How to install

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

The plugin brings the Wireflow skills and the connector; run `/mcp` → `wireflow` → sign in.

Only this skill: `npx skills add wireflowINC/skills --skill ai-pitch-deck-visuals`, or copy `skills/ai-pitch-deck-visuals` into `~/.claude/skills/`, then add the connector with `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp` (Claude.ai and Desktop: custom connector, same URL).

## Works with

- **Claude Code**: the skill is built for it. Install the plugin or use the skills CLI.
- **Claude.ai and Claude Desktop**: add Wireflow as a custom connector. With no shell you get image links rather than saved files.
- **Cursor, Codex and other agents that read `SKILL.md`**: the skills CLI can install it. Generation needs that agent connected to the Wireflow MCP server; we have not tested them ourselves.

## Credits

| What | Credits |
|---|---|
| Outline, inputs, quote | 0 |
| One style: four slide visuals | 43 (10 per Seedream 5 Lite image + 3 for the brief step, measured 4 Nov 2026) |
| Two styles to compare | 86, quoted together before anything runs |

Wireflow's Free plan lets you build and browse and includes a first image after setup; regular rendering needs a paid plan, from US$24 a month.

## What it will not do

- Write titles or copy on the slides. You add text in your deck tool, so it stays editable and spelled right.
- Draw charts, product screens or logos. Put the real ones on top.
- Build the deck file. You get four JPGs to place.
- Read reference images. Inputs are words only.
- Plan a video shot by shot (`ai-storyboard-generator`) or lay out a data explainer (`ai-infographic-generator`).

## Data

- The outline, brand style and audience go to Wireflow through the Wireflow MCP connector (`run_app`), as you.
- Images download from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No keys, scripts or other services.

## FAQ

### How much does one set of slide visuals cost?

43 Wireflow credits: 10 for each of the four Seedream 5 Lite images and 3 for the step that writes the slide briefs (measured 4 Nov 2026). Planning is free, and Claude shows the total and waits for your yes.

### Do I need a Wireflow account?

Yes, to generate the images: a Wireflow account with credits, connected through the Wireflow MCP connector, which signs in without keys. Without it you still get four written slide prompts.

### Which model makes the images?

Claude Haiku 4.5 inside the app writes the four briefs. Seedream 5 Lite draws the cover, then uses it as the reference for the other three so the medium, colours and light carry across.

### Will the slides have my headline on them?

No. The art has no text, and the left side of each image is kept calm for your title. That keeps words editable and avoids misspelled AI text in front of a client.

### Where do the files go?

To `./wireflow-outputs/<date>/pitch-deck/<style>/`: `1-cover.jpg`, `2-problem.jpg`, `3-product.jpg` and `4-closing.jpg`, each 16:9 and around 3000 px wide, with the CDN links in the report.

## In this folder

- `SKILL.md`: the procedure.
- `reference/slide-visuals-guide.md`: how to write slide lines, brand style and audience, and the free written version.
- `examples/`: the real run with all four slides and the inputs.

Built on the [Wireflow AI workflow builder](https://www.wireflow.ai/ai-workflow-builder?ref=skill-ai-pitch-deck-visuals&utm_source=github&utm_medium=skill&utm_campaign=ai-pitch-deck-visuals) with [Wireflow node based image generation](https://www.wireflow.ai/node-based-image-generation?ref=skill-ai-pitch-deck-visuals&utm_source=github&utm_medium=skill&utm_campaign=ai-pitch-deck-visuals). MIT licensed; renders use your Wireflow credits.
