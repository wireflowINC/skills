---
name: ai-product-color-variants
description: "AI product color variants in Claude Code and Claude with Nano Banana Lite through Wireflow: one product photo in, four colorway images out. It checks the photo, turns the colors a store sells into precise recolor notes (name, hex, which parts change), quotes the credits and waits for a yes, then makes four images of the same shot with the same angle, light and background where only the product color changes, and saves them to ./wireflow-outputs. Use when someone asks for colorway images, recolor my product, the same product in other colors, swatch images for variant listings, Shopify or Amazon color options without a reshoot, or what a new color would look like before ordering stock. Without the Wireflow connector it still writes a recolor brief and a photo checklist. To place a product in new scenes use product-photography."
license: MIT
compatibility: "Generation needs the Wireflow MCP connector (https://www.wireflow.ai/api/mcp) and a Wireflow account with credits. The product photo must be reachable at an https URL (the connector's upload link can provide one). Saving files needs a shell."
metadata:
  author: "Wireflow"
  version: "0.1.0"
  app-slug: "skill-ai-product-color-variants"
---

# AI Product Color Variants

A store sells one product in several colors but has a good photo of only one of them. You (Claude) turn the colors they sell into exact recolor notes and check every result; the Wireflow app `skill-ai-product-color-variants` edits the photo four times with Nano Banana Lite so each colorway keeps the original shot and only the product color moves.

## App contract

| Item | Value |
|---|---|
| App slug | `skill-ai-product-color-variants` |
| `product_photo` | `https://` URL of one product photo in its current color (required on every run) |
| `color_1` to `color_4` | One colorway each: a color name, a hex code when the store has one, and which parts change (body, handle, laces, inside). Up to 2,000 characters each |
| Fixed inside the app | A rule block: keep the shape, size, position, angle, crop, light, shadows, background, finish, logos and printed text; recolor only the product |
| Output | Four images in the frame of the input (1024x1024 JPEGs for a square input in our test): `colorway-1` to `colorway-4` |
| Price | 64 credits per run, 16 per image (Nano Banana Lite, measured 2 Dec 2026) |

Always send all five inputs. A missing color falls back to the board's saved demo color (sage green, midnight navy, butter yellow or blush pink), and the person pays for a colorway they never asked for. Fewer than four colors still costs 64; offer a fourth color they might test instead.

## A. Connection check

Look for tools ending in `run_app`, `get_execution`, `get_credit_balance`, `whoami`, `create_upload_link` and `get_upload_link`.

If they are missing, say it in one sentence and give the setup:

- With this plugin: `/mcp` → `wireflow` → Authenticate.
- Plain Claude Code: `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp`, then `/mcp`.
- Claude.ai or Desktop: custom connector, URL `https://www.wireflow.ai/api/mcp`.

Then hand over the free part from `reference/recolor-brief.md`: the photo checklist, the four color notes written for their product, and the recolor prompt that works in any image editor taking a reference photo. Stop there.

## B. Get the photo in

1. Ask for the photo if you do not have it. Best input: one product, whole, plain background, even light, in a mid-tone color. Very dark or very bright products lose detail, and a black product recolored to white often looks painted. Check it against `reference/recolor-brief.md` and mention what would help, without blocking on small things.
2. Turn it into an `https://` URL:
   - Already online: the direct image link.
   - Local file: call `create_upload_link`, give the person the link (opens on a phone, no login), and after they confirm, call `get_upload_link` and use the file's URL.
   - No upload tools: ask for a public direct link.
3. Write one line on what must not change ("matte stoneware mug, rounded body, loop handle, unglazed cream foot ring, no logo"). Every result is checked against it.

## C. Write the four color notes

Ask once for the colors they sell or want to test, any hex or Pantone codes, and which parts take the color. Then write one note per color:

- The name the store uses, plus a short plain description ("Midnight navy, a deep dark blue").
- The hex code when there is one. Models get close, not exact; say so.
- Which parts change and which stay ("body and handle; the foot ring stays raw cream; inside glaze matches").
- Two-tone and simple stripes work; detailed prints and logos do not, because the model redraws them.

Show the four notes in a table and let the person edit any word. More than four colors means more runs: plan them in groups of four. Several products means one run each.

## D. Quote and confirm

Call `whoami` and `get_credit_balance`, then show: "1 run x 64 credits = 64 credits for 4 colorways. Balance: 900." For more groups or products, multiply and show the total. If the balance is short, stop and say so. Nothing runs until the person says yes to these notes and this cost.

## E. Generate

One `run_app` per group of four colors:

```json
{ "slug": "skill-ai-product-color-variants", "inputs": { "product_photo": "https://...", "color_1": "<note 1>", "color_2": "<note 2>", "color_3": "<note 3>", "color_4": "<note 4>" } }
```

Poll `get_execution` every 5 seconds while the status is `PENDING`, `RUNNING` or `IN_PROGRESS`. Wait until all four outputs are listed. On `FAILED`, `CANCELLED` or `TIMEOUT`, stop and quote the error word for word.

## F. Inspect, save, report

Save each image as `./wireflow-outputs/<YYYY-MM-DD>/color-variants/<product-slug>_<color-slug>.jpg` with `curl -sSL -o <file> <output url>` or PowerShell `Invoke-WebRequest -Uri <url> -OutFile <file>`. Keep the extension from the URL.

Put each colorway next to the original and check:

- Same shape, size and position in the frame? Edits sometimes reframe slightly or round off an edge.
- Same light, shadow and background? The background must not pick up the new color.
- Same finish: matte stays matte.
- Logos, labels and text unchanged and readable.
- Parts meant to stay (soles, zips, a raw foot ring) kept their color.
- Close to the hex? Name it when a color drifts lighter, darker or more saturated, and remind the person to compare with a physical sample before listing.

Name every miss per file. A redo of the group is a new run, 64 credits, after a yes.

End with a table (color, file, CDN link) and the credits used (balance before minus after). Offer:

- The next group of colors or the next product (one quote for the batch).
- The board in Wireflow, to change the rules or add a white-background or resize step: `https://www.wireflow.ai/flow/cmx5jo0th000dkz07tmcyhxau?ref=skill-ai-product-color-variants&utm_source=github&utm_medium=skill&utm_campaign=ai-product-color-variants`

## Guardrails

- Spend only after a yes to the exact notes and cost.
- These are previews of a color, not photos of stock. If the store lists a color it does not make yet, say the listing should not promise it ships.
- Never add or change logos, labels, certifications, prices or claims.
- Use only photos the person has the right to use.
- Keep keys and passwords out of prompts and files.
- When Wireflow refuses or a tool errors, quote the exact message and offer `send_feedback` if it exists.
