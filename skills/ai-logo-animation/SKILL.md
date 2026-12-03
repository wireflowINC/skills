---
name: ai-logo-animation
description: "AI logo animation in Claude Code and Claude with Pixverse v6 through Wireflow: a static logo to a 5 second brand sting. Takes a logo image, picks a motion style that keeps the mark readable (light sweep, particles, ink bloom, slow push-in, glitch pop), matches the backdrop to the logo file, quotes the credits and waits for a yes, then renders one MP4 and saves it to ./wireflow-outputs. Use when a designer, agency or small brand asks to animate a logo, make a logo intro or outro for YouTube, a logo reveal for a client, a brand sting for Reels or TikTok, or a moving version of a logo for a pitch. Without the Wireflow connector it still writes motion briefs to use in any image-to-video tool. For product photos use ecommerce-product-video; for scenes from text use ai-video-generation."
license: MIT
compatibility: "Generation needs the Wireflow MCP connector (https://www.wireflow.ai/api/mcp) and a Wireflow account with credits on a paid plan. The logo must be at an https URL or uploaded through the connector. Saving files needs a shell."
metadata:
  author: "Wireflow"
  version: "0.1.0"
  app-slug: "skill-ai-logo-animation"
---

# AI Logo Animation

Someone has a finished logo and needs it to move: a two-second hold at the end of a YouTube video, a sting before a client reel, a branded opener for a pitch. You (Claude) turn their logo and a few words about the brand into three inputs. The Wireflow app `skill-ai-logo-animation` uses the logo as the first frame and Pixverse v6 animates the five seconds that follow, with fixed rules that keep the mark and lettering as drawn.

## App contract

| Item | Value |
|---|---|
| App slug | `skill-ai-logo-animation` |
| `logo` | `https://` URL of the logo image. It is the first frame. Always send it |
| `motion_style` | What moves around the logo and how the clip ends, up to 2,000 characters |
| `background_color` | The backdrop color, ideally the same as the logo file's background |
| Fixed in the app | Keep-the-logo rules (same mark, colors and spelling, motion around the logo, still and centred at the end) and a negative prompt against warped or misspelled letters |
| Output | One MP4, 5 seconds, 720p, no audio requested. The app sets 16:9, but the test clip followed the logo file: a square logo gave a 960x960 clip |
| Price | 45 credits per clip (Pixverse v6, 9 credits a second; the test charged 45 on 2 Dec 2026) |

Send all three inputs on every run. Any input left out falls back to the app's saved demo (an invented candle brand's logo), and that logo would end up in the clip.

## Step A: connected?

Look for tools ending in `run_app`, `get_execution`, `get_credit_balance` and `whoami`, plus `create_upload_link` and `get_upload_link` for local files.

If they are missing, say in one sentence that rendering needs the Wireflow connector, then give the setup:

- Plugin installed: `/mcp` → `wireflow` → Authenticate.
- Plain Claude Code: `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp`, then `/mcp`.
- Claude.ai or Desktop: custom connector, URL `https://www.wireflow.ai/api/mcp`.

Then give the free version from `reference/logo-motion-guide.md`: two motion briefs filled in for their brand and the keep-the-logo rule, ready for any image-to-video tool. Stop there.

## Step B: get the logo right

The first frame decides most of the result. Ask for, or check:

- The logo centred with clear space on all sides. A logo that touches the edges gives the motion nowhere to go.
- A solid background. Transparent PNGs were not tested; place the logo on its brand background first.
- The shape they need. In our test the clip took the shape of the image, so a square logo gives a square clip. For a 16:9 YouTube intro, ask for the logo on a 16:9 canvas; for Reels, 9:16.
- Their own logo or a client's logo they are allowed to use.

Local file: call `create_upload_link`, send the link, then `get_upload_link` once they have uploaded, and use the returned URL.

## Step C: choose the motion

Pick one style from `reference/logo-motion-guide.md` to suit the brand: light sweep for calm or premium brands, particles or glitch pop for tech and events, ink bloom or a material moment for lifestyle brands. Agencies often want two options for a client; that is two runs.

Write `motion_style` as: what moves, where (around the logo, not through the letters), the pace, and end with "the logo holds still for the last second". Keep new words out of the brief: taglines tend to appear in the clip misspelled. Write `background_color` as the logo file's background color with a hex code.

Show the three inputs in a short table and let the person change them.

## Step D: quote and confirm

Call `whoami` and `get_credit_balance`, then say, for example: "1 logo sting x 45 credits = 45 credits. Balance: 620." For two styles, say 90. Run nothing until the person says yes to these inputs and this price. Video needs a paid Wireflow plan; if the run is refused for that, say so plainly.

## Step E: render

```json
{ "slug": "skill-ai-logo-animation", "inputs": { "logo": "https://...", "motion_style": "A soft band of warm light glides across the logo from left to right, the camera stays still, and the logo holds still for the last second.", "background_color": "Warm cream #F4EDE1, matching the logo file." } }
```

Poll `get_execution` every 5 seconds at first, then every 15, and tell the person it is rendering. Allow a few minutes. `COMPLETED` returns the MP4 URL. On `FAILED`, `CANCELLED` or `TIMEOUT`, stop and quote the error.

Save to `./wireflow-outputs/<YYYY-MM-DD>/logo-sting-<style>.mp4` with `curl -sSL -o <file> <output url>` or PowerShell `Invoke-WebRequest -Uri <url> -OutFile <file>`.

## Step F: check the clip

If a frame tool is available, look at the first, middle and last frames. Check:

- The last frame: is the logo back to its own shapes and colors, centred and readable? That is the frame people will pause on.
- Spelling: every letter of the wordmark against the original.
- Color: did the effect leave its color on the mark (a gold sweep turning a dark logo gold)?
- Extra things: a second logo, stray text, a person.

Say plainly what frames cannot show: smoothness and timing. Name each problem. A re-render costs 45 credits again and needs a new yes with the change named.

## Step G: hand over

Report the file path, the CDN link and the credits used (balance before minus after). Then offer:

- A second style for comparison, quoted first.
- The board in Wireflow, to change length, resolution, turn on audio or swap the model: `https://www.wireflow.ai/flow/cmx5jhtx80005kz07k1f2ulqb?ref=skill-ai-logo-animation&utm_source=github&utm_medium=skill&utm_campaign=ai-logo-animation`

## Guardrails

- Spend only after a yes to the exact inputs and cost.
- Animate only logos the person owns or is allowed to use. Never recreate another company's logo.
- Never promise the logo stays perfect: the model can bend the mark mid-clip. The person checks the final frame before it goes out.
- Keep keys and passwords out of prompts and files.
- When Wireflow refuses or a tool errors, quote the exact message and offer `send_feedback` if it exists.
