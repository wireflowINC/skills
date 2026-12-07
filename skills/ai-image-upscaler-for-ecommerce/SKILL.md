---
name: ai-image-upscaler-for-ecommerce
description: "AI image upscaler for ecommerce in Claude Code and Claude with Crystal Upscaler through Wireflow: sharper product photos at twice the size. Takes up to four low-resolution product or supplier photos per run, checks them, shows the credit cost and waits for a yes, then runs a published Wireflow app that doubles the width and height of each photo without redrawing the product, and saves the results to ./wireflow-outputs. Use when someone asks to upscale product photos, enlarge a small supplier image, make a blurry listing photo sharper, raise image resolution for Shopify, Etsy or Amazon zoom, or batch upscale catalog images. Without the Wireflow connector it still gives a resolution checklist and a free manual resize guide."
license: MIT
compatibility: "Upscaling needs the Wireflow MCP connector (https://www.wireflow.ai/api/mcp) and a Wireflow account with credits. Each photo must be reachable at an https URL. Saving files needs a shell."
metadata:
  author: "Wireflow"
  version: "0.1.0"
  app-slug: "skill-ai-image-upscaler-for-ecommerce"
---

# AI Image Upscaler for Ecommerce

Supplier photos often arrive small: 800 or 1000 pixels on the long side, a little soft, fine on a phone and blurry once a shopper zooms in. Your job is to gather those photos, say which ones will gain from an upscale, quote the price and save the results. The Wireflow app `skill-ai-image-upscaler-for-ecommerce` does the work: Crystal Upscaler at 2x with creativity 0, so the photo gets sharper and bigger while the product, label and background stay as they were.

## App contract

| Item | Value |
|---|---|
| App slug | `skill-ai-image-upscaler-for-ecommerce` |
| `product_photo_1` | `https://` URL of a product photo. Send it on every run |
| `product_photo_2` to `product_photo_4` | Optional `https://` URLs of more photos |
| Fixed inside the app | Crystal Upscaler on each photo, scale 2x, creativity 0 |
| Output | One JPEG per photo at twice the width and height (768x1024 in, 1536x2048 out) |
| Price | 6 credits a photo in our test, for photos from 0.8 to 2.4 megapixels; 24 for four |

If `product_photo_1` is missing, the app upscales its saved demo photo (a noodle cup) and charges for it.

## A. Connection check

Check for tools whose names end in `run_app`, `get_execution`, `get_credit_balance` and `whoami`. For photos on disk you also need `create_upload_link` and `get_upload_link`.

If they are missing, say in one sentence that upscaling runs on Wireflow and needs its connector:

- Plugin users: `/mcp`, choose `wireflow`, Authenticate.
- Claude Code without the plugin: `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp`, then `/mcp`.
- Claude.ai or Desktop: add a custom connector with the URL `https://www.wireflow.ai/api/mcp`.

Then give the free part from `reference/upscale-guide.md` (the resolution checklist and the manual resize steps) and stop.

## B. Gather the photos

1. Ask for the photos. Links work as they are. For a local file, call `create_upload_link`, let the person open it and upload, then `get_upload_link` returns the https URL.
2. Ask where the photos will go (a marketplace listing, a store page, print). That decides how big is big enough.
3. More than four photos: batch them in fours and keep a numbered list so each output maps back to its source.

## C. Check before anyone pays

For each photo, say what the upscale will and will not do:

- Small but clean (sharp edges, little noise): a good candidate. The result is twice the size and crisper.
- Already 2,000 pixels or more on the long side: it probably does not need it. Say so. A photo much larger than 2.4 megapixels may also cost more than 6 credits, because the price list charges by the megapixel.
- Heavy blur, motion shake or strong JPEG blocks: the upscale cleans some of it but cannot invent detail that was never there. Set that expectation.
- A transparent PNG: the output is a JPEG, so the transparency is lost. Upscale the photo before the background is removed, not after.
- Tiny text on a label: creativity 0 keeps it as it is, but text that is unreadable in the source stays unreadable.

## D. Quote and wait for a yes

Call `whoami` and `get_credit_balance`. Show the batches and the total, for example: "2 runs: 4 photos + 2 photos = 6 x 6 = 36 credits. Balance: 820." If the balance is too low, stop and say so. Run nothing until the person agrees to these photos at this price.

## E. Run

One `run_app` call per batch:

```json
{ "slug": "skill-ai-image-upscaler-for-ecommerce", "inputs": { "product_photo_1": "https://example.com/lamp.jpg", "product_photo_2": "https://example.com/vase.jpg" } }
```

Send only the slots that have photos. Poll `get_execution` every 5 seconds until the status is no longer `PENDING`, `RUNNING` or `IN_PROGRESS`. A batch took about 15 seconds in our test.

With fewer than four photos, expect the run to end as `FAILED` with the error "Image Url is empty. Upload one in the node or connect an image node." That message comes from the empty slots. The photos you sent are still upscaled, listed in the outputs and charged as normal (our one-photo test charged 6). Take those outputs and tell the person the status is a known quirk, not a lost photo. Any other error, or a missing output for a slot you filled, is a real failure: quote the exact message and stop that batch.

## F. Check, save, report

Save each result as `./wireflow-outputs/<YYYY-MM-DD>/upscaled-<nn>-<product>.jpg` with `curl -sSL -o <file> <output url>` or `Invoke-WebRequest -Uri <url> -OutFile <file>`, numbered in the order of the photo list.

Open each file before you hand it over and compare it with the source:

- Size: twice the width and height of the source.
- The product is the same: shape, colour, logo and label text unchanged.
- No new artefacts: halos along edges, waxy skin on models, invented texture on plain surfaces.

Name any problem with the photo number. A re-run costs the same again and needs a new yes; a better source photo usually helps more.

Report the saved files, their pixel sizes, the CDN links and the credits used (balance before minus after). Then offer:

- More batches from the same catalog, quoted together.
- The app's board in Wireflow, to change the scale or add steps: `https://www.wireflow.ai/flow/cmx6yyq1p0003l80840ubdrz8?ref=skill-ai-image-upscaler-for-ecommerce&utm_source=github&utm_medium=skill&utm_campaign=ai-image-upscaler-for-ecommerce`

## Guardrails

- Spend nothing without a yes to these photos and this price.
- Upscale only photos the person has the right to use.
- Never promise a result passes a marketplace's image rules. The person checks the current rules for their store.
- Never put keys or passwords in inputs or files.
- When Wireflow refuses a request or a tool errors, quote the exact message and offer `send_feedback` if that tool exists.
