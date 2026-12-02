---
name: ai-tshirt-design-generator
description: "AI t-shirt design generator in Claude Code and Claude with Recraft V4 through Wireflow: three print-ready apparel graphics from one theme. It turns a theme, style, ink colors and audience into app inputs, quotes the credits and waits for a yes, then one app run draws three different designs, each on a plain background, saved to ./wireflow-outputs. Use when a print-on-demand seller, Etsy or Shopify store owner, band, cafe or small brand asks for shirt designs, merch graphics, a hoodie or tote print, or ideas for a merch drop. Without the Wireflow connector it still writes three design prompts by hand. For editable SVG art use ai-vector-illustration-generator; for any other picture use ai-image-generation."
license: MIT
compatibility: "Generation needs the Wireflow MCP connector (https://www.wireflow.ai/api/mcp) and a Wireflow account with credits. Inputs are text only. Saving files needs a shell."
metadata:
  author: "Wireflow"
  version: "0.1.0"
  app-slug: "skill-ai-tshirt-design-generator"
---

# AI T-Shirt Design Generator

A store owner needs new shirts for a print-on-demand shop or a merch drop and has a theme but no designer. You (Claude) turn the brief into four short inputs. The Wireflow app `skill-ai-tshirt-design-generator` has Claude Haiku 4.5 write three different design ideas on that theme, and Recraft V4 draws each one as a standalone graphic on a plain background. The person uploads the files to their print-on-demand service or sends them to a printer.

## App contract

| Item | Value |
|---|---|
| App slug | `skill-ai-tshirt-design-generator` |
| `theme` | What the designs are about, plus an optional slogan of five words or fewer in double quotes. Up to 2,000 characters |
| `style` | The look shared by all three: retro screen print, minimal line art, streetwear, kawaii, badge, grunge |
| `colors` | Ink colors with hex codes if known, the background color, and a limit on the number of inks |
| `audience` | Who wears it and where it sells |
| Inside the app | Claude Haiku 4.5 returns three design prompts as JSON. Each goes to its own Recraft V4 node (portrait 3:4, standard quality) with fixed print rules: one isolated graphic, plain background, bold shapes, no mockup |
| Output | Three portrait images, `design-1` to `design-3`, 896x1216 webp in the test |
| Price | 40 credits per run: 13 per Recraft V4 image plus 1 for the brief step (measured 1 Dec 2026; the price list shows 3 for the brief step, so quote 42) |

Send all four inputs on every run. Any input you leave out falls back to the saved demo (a sourdough bakery), and the bakery will turn up in the designs.

## A. Connection check

Look for tools whose names end in `run_app`, `get_execution`, `get_credit_balance` and `whoami`.

If they are missing, say so in one sentence and give the setup:

- Plugin installed: `/mcp` → `wireflow` → Authenticate.
- Plain Claude Code: `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp`, then `/mcp`.
- Claude.ai or Desktop: custom connector, URL `https://www.wireflow.ai/api/mcp`.

Then give the free version from `reference/tshirt-design-guide.md`: three design prompts you write yourself, for a designer or any image tool. Stop there.

## B. Get the brief

Ask in one message:

1. The theme: the store, the event or the joke the shirt is about.
2. A slogan, if they want one, of five words or fewer. Otherwise no words.
3. The style and the shirt color it prints on.
4. How many ink colors they can afford, and the colors.
5. Who buys it.

If they paste a product listing or a brand page, pull these out yourself and show what you picked.

## C. Write the inputs

Use `reference/tshirt-design-guide.md`.

- The theme names pictures: "a jar of sourdough starter walked on a leash" gives the model something to draw, while "we love bread" does not.
- Put the slogan in double quotes inside `theme`, and use no other double quotes in any input: the app passes the text through a JSON step.
- Set the background in `colors` to match the shirt: cream or white for light shirts, black or navy for dark ones.
- Replace brand names, sports teams, characters, film titles and artists with plain descriptions. Store owners get takedowns for these.

Show a table (theme, style, colors, audience) and let the person change it.

## D. Quote and confirm

Call `whoami` and `get_credit_balance`, then say, for example: "1 run x 42 credits = 42 credits for 3 t-shirt designs. Balance: 840." If the balance is too low, stop and say so. Run nothing until the person says yes to this table and this price.

## E. Run it

One `run_app` per brief:

```json
{ "slug": "skill-ai-tshirt-design-generator", "inputs": { "theme": "...", "style": "...", "colors": "...", "audience": "..." } }
```

Poll `get_execution` every 5 seconds while the status is `PENDING`, `RUNNING` or `IN_PROGRESS`. The test run took under a minute. On `FAILED`, `CANCELLED` or `TIMEOUT`, stop and quote the error. A `json_extract_field` error means the brief step returned broken JSON: offer one retry after a new yes.

## F. Check, save, report

Save to `./wireflow-outputs/<YYYY-MM-DD>/tshirt-designs/<theme-slug>/` with `curl -sSL -o <file> <output url>` or PowerShell `Invoke-WebRequest -Uri <url> -OutFile <file>`, as `design-1.webp`, `design-2.webp` and `design-3.webp`.

Open each image before you report:

- Spelling: check every word against the slogan they gave.
- Extra words: Recraft V4 likes lettering. In the test it added a short phrase to the two designs that were meant to have none. Name each one and ask if it is a keeper.
- Background: is it one flat color with no shirt, frame or shadow? A plain background is easy to remove in the print-on-demand tool or with a cutout step.
- Print risk: thin lines, halftone dots and soft color edges can blur on DTG prints. Say where they are.
- Anything that looks like a real logo, mascot or character.

List each problem by file. A redo is another run at 42 credits and needs a yes.

Report a table (design, file, CDN link), the credits used (balance before minus after) and one line on size: the files come out around 900x1200 px, which is fine for mockups and listings but needs upscaling before a full-front print. Offer:

- Another run for a new theme or a different style, quoted first.
- The board in Wireflow, to change the size, add an upscaler or a background-removal step: `https://www.wireflow.ai/flow/cmx44mwoj0005kz08snguxd5o?ref=skill-ai-tshirt-design-generator&utm_source=github&utm_medium=skill&utm_campaign=ai-tshirt-design-generator`

## Guardrails

- Spend only after a yes to the exact table and cost.
- No trademarks, team names, characters, celebrities or a living artist's named style. These get listings pulled.
- The person checks a design before selling it. Say so once in the report.
- Keep keys and passwords out of prompts and files.
- When Wireflow refuses or a tool errors, quote the exact message and offer `send_feedback` if it exists.
