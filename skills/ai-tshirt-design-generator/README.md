# AI T-Shirt Design Generator for Claude Code

| Design 1 | Design 2 | Design 3 |
|---|---|---|
| ![Cartoon sourdough starter jar walking on a red leash above the slogan Feed Me At 6AM](examples/starter-tee-1-feed-me.jpg) | ![Starter jar in sunglasses lounging in a bread-shaped dog bed inside circular lettering](examples/starter-tee-2-dog-bed.jpg) | ![Three stacked glass starter jars with dog bones around them and bubbly lettering](examples/starter-tee-3-jar-stack.jpg) |

*One run: three shirt designs for a sourdough bakery whose starter is treated like a pet dog. Made with this skill on 1 Dec 2026 with Recraft V4 for 40 credits. Inputs, receipt and honest notes in [examples](examples/EXAMPLES.md).*

This skill is an AI t-shirt design generator for print-on-demand stores and brand merch. Give Claude a theme, a style and your ink colors. Claude writes four short inputs and quotes the credits. After your yes, one Wireflow app run draws three different designs on that theme. Each one is a standalone graphic on a plain background, ready to place in Printful, Printify, Redbubble or your printer's template.

No Wireflow connection? Claude still writes three design prompts for a designer or any image tool.

## Try it

```text
Make three shirt designs for our sourdough bakery. Joke: we treat our starter
like a pet dog, walks on a leash, naps in a dog bed. Slogan "Feed Me At 6AM".
Retro 70s screen print, brown, wheat and black on cream, four inks max.
Buyers are regulars and home bakers.
```

Also triggered by: "merch ideas for my band", "print on demand shirt graphics", "a hoodie design for our cafe", "tote bag print for a market stall".

## How to install

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

The plugin brings the Wireflow skills and the connector; run `/mcp` → `wireflow` → sign in.

Only this skill: `npx skills add wireflowINC/skills --skill ai-tshirt-design-generator`, or copy `skills/ai-tshirt-design-generator` into `~/.claude/skills/`, then add the connector with `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp` (Claude.ai and Desktop: custom connector, same URL).

## Works with

- **Claude Code**: the skill is built for it. Install the plugin or use the skills CLI.
- **Claude.ai and Claude Desktop**: add Wireflow as a custom connector. With no shell you get image links instead of saved files.
- **Cursor, Codex and other agents that read `SKILL.md`**: the skills CLI can install it. Generation needs that agent connected to the Wireflow MCP server, and we have not tested them ourselves.

## Credits

| What | Credits |
|---|---|
| Brief, inputs, quote | 0 |
| One run: three designs | 42 quoted (13 per Recraft V4 image + 3 for the brief step on the price list); the test charged 40 |
| A second theme or style | Another 42, quoted before it runs |

Wireflow's Free plan lets you build and browse and includes a first image after setup. Regular rendering needs a paid plan, from US$24 a month.

## What it will not do

- Make mockups of the shirt on a person or a hanger. You get the flat graphic.
- Hand over print-size files. The images come out around 900x1200 px; upscale them before a full-front print.
- Give a transparent background. The background is one plain color that your print-on-demand tool or a cutout step can remove.
- Copy logos, team crests, characters or a named artist's style.
- Make editable SVG art (`ai-vector-illustration-generator`) or general pictures (`ai-image-generation`).

## Data

- The theme, style, colors and audience go to Wireflow through the Wireflow MCP connector (`run_app`), as you.
- Images download from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No keys, scripts or other services.

## FAQ

### How much does one set of t-shirt designs cost?

42 Wireflow credits are quoted per run: 13 for each of the three Recraft V4 images and 3 for the brief step on the price list. The test run on 1 Dec 2026 charged 40. Planning is free, and Claude shows the total and waits for your yes.

### Do I need a Wireflow account?

Yes, to generate the designs: a Wireflow account with credits, connected through the Wireflow MCP connector, which signs in without keys. Without it you still get three written design prompts.

### Which model draws the designs?

Claude Haiku 4.5 inside the app writes three different design ideas from your theme. Recraft V4 draws each one at portrait 3:4 with fixed print rules: one isolated graphic, plain background, bold shapes and no mockup.

### Can I sell the designs?

Check each design before you list it. The skill keeps brand names, teams and characters out of the inputs, but you are the one who decides a design is original enough for your store.

### Where do the files go?

To `./wireflow-outputs/<date>/tshirt-designs/<theme>/` as `design-1.webp`, `design-2.webp` and `design-3.webp`, with the CDN links in the report.

## In this folder

- `SKILL.md`: the procedure.
- `reference/tshirt-design-guide.md`: how to write the theme, style and colors, print tips, and the free written version.
- `examples/`: the real run with all three designs and the inputs.

Built on the [Wireflow AI workflow builder](https://www.wireflow.ai/ai-workflow-builder?ref=skill-ai-tshirt-design-generator&utm_source=github&utm_medium=skill&utm_campaign=ai-tshirt-design-generator) with [Wireflow node based image generation](https://www.wireflow.ai/node-based-image-generation?ref=skill-ai-tshirt-design-generator&utm_source=github&utm_medium=skill&utm_campaign=ai-tshirt-design-generator). MIT licensed; renders use your Wireflow credits.
