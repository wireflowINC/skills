---
name: ai-pitch-deck-visuals
description: "AI pitch deck visuals in Claude Code and Claude with Seedream 5 Lite through Wireflow: four matching 16:9 slide images from a deck outline. It turns the outline, brand style and audience into app inputs, quotes the credits and waits for a yes, then one app run draws a cover, a problem slide, a product slide and a closing slide in one look, with no text and the left side clear for your titles, saved to ./wireflow-outputs. Use when an agency, founder or freelancer asks for slide art, deck imagery, background images for a client pitch or investor deck, or visuals for a new business presentation. Without the Wireflow connector it still writes four slide image prompts by hand. For a video shot sequence use ai-storyboard-generator; for charts and data explainers use ai-infographic-generator."
license: MIT
compatibility: "Generation needs the Wireflow MCP connector (https://www.wireflow.ai/api/mcp) and a Wireflow account with credits. Inputs are text only. Saving files needs a shell."
metadata:
  author: "Wireflow"
  version: "0.1.0"
  app-slug: "skill-ai-pitch-deck-visuals"
---

# AI Pitch Deck Visuals

Someone has a deck to present (an agency pitch, a client proposal, a seed round) and the slides are text on white. You (Claude) turn their outline into three short inputs; the Wireflow app `skill-ai-pitch-deck-visuals` has Claude Haiku 4.5 write one image brief per slide and Seedream 5 Lite draw them as a set. The person adds titles and copy in their own deck tool.

## App contract

| Item | Value |
|---|---|
| App slug | `skill-ai-pitch-deck-visuals` |
| `deck_outline` | What the deck is for, then one line each for the cover, problem, product and closing slides. Up to 2,000 characters |
| `brand_style` | Medium (photo, 3D, illustration), palette with hex codes if known, light and mood |
| `audience` | Who sees the deck and where: investors in a first meeting, a client marketing team, a board |
| Inside the app | Claude Haiku 4.5 returns four prompts as JSON. Slide 1 is drawn from its prompt; slides 2 to 4 take slide 1 as the reference for medium, palette and light, each with a new subject |
| Output | Four 16:9 JPGs with no text: `slide-1` cover, `slide-2` problem, `slide-3` product, `slide-4` closing (3416x1920 or 3072x1728 in the test) |
| Price | 43 credits per run: 10 per Seedream 5 Lite image plus 3 for the brief step (measured 4 Nov 2026) |

Send all three inputs on every run. A missing one falls back to the saved demo (a nursing app seed deck) and that subject will show up in the slides.

## A. Connection check

Look for tools whose names end in `run_app`, `get_execution`, `get_credit_balance` and `whoami`.

If they are not there, say so in one sentence and give the setup:

- Plugin installed: `/mcp` → `wireflow` → Authenticate.
- Plain Claude Code: `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp`, then `/mcp`.
- Claude.ai or Desktop: custom connector, URL `https://www.wireflow.ai/api/mcp`.

Then hand over the free version from `reference/slide-visuals-guide.md`: four slide image prompts written by you, for a designer or any image tool. Stop there.

## B. Get the deck

Ask in one message:

1. What the deck is for and who it is for.
2. One line per slide: the cover idea, the problem, the product or offer, the closing ask.
3. The look: photo or illustration, brand colours, the mood, and what it must not look like.
4. One style or two to compare. Each style is one run.

If they paste a full deck or a script, pull the four slide lines out yourself and show what you picked.

## C. Write the inputs

Use `reference/slide-visuals-guide.md`.

- Each slide line names a picture, not a message: "a nurse dictating in a parked car" works, "we save time" does not.
- Keep the product slide to a real moment of use. Screens and charts come out garbled; put real UI screenshots and numbers on the slide yourself.
- Replace brand, artist and film names with plain descriptions.
- No double quotes in any input: the app passes the outline through a JSON step.

Show a table (style, deck_outline, brand_style, audience) and let the person change it.

## D. Quote and confirm

Call `whoami` and `get_credit_balance`, then say, for example: "1 style x 43 credits = 43 credits for 4 slide visuals. Balance: 820." If the balance is too low, stop and say so. Do not run anything until the person says yes to this table and this price.

## E. Run it

One `run_app` per style:

```json
{ "slug": "skill-ai-pitch-deck-visuals", "inputs": { "deck_outline": "...", "brand_style": "...", "audience": "..." } }
```

Poll `get_execution` every 5 seconds while the status is `PENDING`, `RUNNING` or `IN_PROGRESS`. The test took a little over a minute: slide 1 finishes first and the others wait for it. On `FAILED`, `CANCELLED` or `TIMEOUT`, stop that style and quote the error. A `json_extract_field` error means the brief step returned broken JSON; offer one retry, after a new yes.

## F. Check, save, report

Save to `./wireflow-outputs/<YYYY-MM-DD>/pitch-deck/<style-slug>/` with `curl -sSL -o <file> <output url>` or PowerShell `Invoke-WebRequest -Uri <url> -OutFile <file>`, as `1-cover.jpg`, `2-problem.jpg`, `3-product.jpg`, `4-closing.jpg`.

Open each image before you report:

- Is the left side calm enough for a title? The cover and closing usually are; busy scenes fill it.
- Do the four share light and colour? Slide 1's room or setting can leak into a later slide; say so when it does.
- Look for stray writing: maps, labels, number plates and signs pick up letter-like marks.
- Nothing that reads as a real brand, and people who match the audience the deck describes.

List each miss by file. A redo is another run at 43 credits and needs a yes.

Report a table (slide, file, CDN link), the credits used (balance before minus after) and a line on which slides are ready to drop in. Offer:

- A second style for the same deck, quoted first.
- The board in Wireflow, to add a fifth slide or change the size: `https://www.wireflow.ai/flow/cmw1k9l0j000el807xydym2br?ref=skill-ai-pitch-deck-visuals&utm_source=github&utm_medium=skill&utm_campaign=ai-pitch-deck-visuals`

## Guardrails

- Spend only after a yes to the exact table and cost.
- No real people, celebrities, competitor logos or a living artist's named style.
- Keep confidential deal terms, revenue figures and unreleased client names out of the inputs; the art does not need them.
- Keep keys and passwords out of prompts and files.
- When Wireflow refuses or a tool errors, quote the exact message and offer `send_feedback` if it exists.
