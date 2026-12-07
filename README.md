# Wireflow Skills for Claude Code

Claude Code skills for AI image generation and AI video generation, powered by Wireflow. Each skill does the thinking in Claude (prompt, shot plan, scene choice, cost quote) and runs the generation as a published Wireflow app over the Wireflow MCP connector. Nothing is spent until you say yes.

<!-- catalog:start -->

| Skill | What it does | Model in its app | Credits per run | Example |
|---|---|---|---|---|
| [ai-image-generation](skills/ai-image-generation/) | Text to image in any common aspect ratio, with a proper prompt written for you | Flux Pro Ultra | 19 | [Lisbon bicycle](skills/ai-image-generation/examples/EXAMPLES.md) |
| [ai-video-generation](skills/ai-video-generation/) | Text or start image to a 5 second 16:9 clip, shot planned first | MiniMax Hailuo 03 Max Turbo | about 40 | [Paper boat](skills/ai-video-generation/examples/EXAMPLES.md) |
| [product-photography](skills/product-photography/) | One product photo to white background, lifestyle, in-hand, flat lay and more | Nano Banana Lite | 16 | [Candle jar](skills/product-photography/examples/EXAMPLES.md) |
| [amazon-product-images](skills/amazon-product-images/) | One real product photo to a listing gallery: main image draft on white, feature infographic, lifestyle, size, detail and more, 2K squares | Seedream 5 Lite | about 10 | [Serum listing](skills/amazon-product-images/examples/EXAMPLES.md) |
| [ugc-ad-generator](skills/ugc-ad-generator/) | Product photo, hook and an AI creator to a 6 second vertical talking UGC clip with sound | Seedream 5 Lite + Veo 3.1 Lite | about 106 (list) | [Canvas tote](skills/ugc-ad-generator/examples/EXAMPLES.md) |
| [ai-ad-creative-generator](skills/ai-ad-creative-generator/) | Ad concepts and headlines rendered as static ad variations in 1:1, 4:5 and 9:16 at once, words spelled exactly | Nano Banana 2 | 60 (3 images) | [Mug ad](skills/ai-ad-creative-generator/examples/EXAMPLES.md) |
| [bulk-image-generation](skills/bulk-image-generation/) | A CSV or list to a folder of images plus a manifest, one quote and one yes for the whole batch | Flux Pro Ultra | 19 per row | [Catalog batch](skills/bulk-image-generation/examples/EXAMPLES.md) |
| [ecommerce-product-video](skills/ecommerce-product-video/) | Product photo as the first frame to a 6 second product clip: orbit, light sweep, push-in, turntable | MiniMax Hailuo 03 Max Turbo | 48 | [Serum orbit](skills/ecommerce-product-video/examples/EXAMPLES.md) |
| [ai-workflow-runner](skills/ai-workflow-runner/) | Runs your own Wireflow workflows from a plain request, once or over a CSV, with a cost estimate first | Your workflow's models | Varies (test run: 5) | [Teapot run](skills/ai-workflow-runner/examples/EXAMPLES.md) |
| [wan-3-0-product-video](skills/wan-3-0-product-video/) | Product photo as the start frame to a 5 second Wan 3.0 clip with its own sound: crackle, fizz, steam | Wan 3.0 | 58 | [Candle push-in](skills/wan-3-0-product-video/examples/EXAMPLES.md) |
| [heygen-video-product-video](skills/heygen-video-product-video/) | Product photo, presenter and a short script to an 8 second vertical HeyGen Video clip of a presenter holding the product, voice included | HeyGen Video | 72 | [Serum routine](skills/heygen-video-product-video/examples/EXAMPLES.md) |
| [brand-consistent-images](skills/brand-consistent-images/) | Your logo, product photo and palette to on-brand square images that keep the logo and product as given | Nano Banana Lite | 16 | [Candle brand](skills/brand-consistent-images/examples/EXAMPLES.md) |
| [ai-thumbnail-maker](skills/ai-thumbnail-maker/) | Three 16:9 YouTube thumbnail concepts from a video title, headline spelled exactly | Ideogram 4.5 | 57 (3 images) | [Cold plunge thumbnails](skills/ai-thumbnail-maker/examples/EXAMPLES.md) |
| [ai-fashion-model-photos-for-ecommerce](skills/ai-fashion-model-photos-for-ecommerce/) | A flat-lay garment on an AI model: front, 3/4 and lifestyle catalog shots, garment unchanged | Nano Banana Lite | 48 (3 images) | [Sage shirt dress on a model](skills/ai-fashion-model-photos-for-ecommerce/examples/EXAMPLES.md) |
| [ai-instagram-carousel-generator](skills/ai-instagram-carousel-generator/) | A 6-slide Instagram or LinkedIn carousel from a topic or blog post, one brand style, your words on every slide | Seedream 5 Lite | 60 (6 images) | [Content plan carousel](skills/ai-instagram-carousel-generator/examples/EXAMPLES.md) |
| [ai-infographic-generator](skills/ai-infographic-generator/) | Two portrait infographic layouts (process, comparison, list, data) from a brief, article or stats, text spelled exactly | Ideogram 4.5 | 38 (2 images) | [Blog repurposing infographic](skills/ai-infographic-generator/examples/EXAMPLES.md) |
| [ai-storyboard-generator](skills/ai-storyboard-generator/) | A 6-panel storyboard for a video ad or client pitch from a script or brief, the same character and look in every frame | Seedream 5 Lite | 60 (6 images) | [Bike repair ad storyboard](skills/ai-storyboard-generator/examples/EXAMPLES.md) |
| [ai-voiceover-for-ugc-ads](skills/ai-voiceover-for-ugc-ads/) | Rewrites an ad script for speaking and returns 3 MP3 voice takes to A/B under your footage | Minimax Speech 02 HD | 51 | [3 voice takes](skills/ai-voiceover-for-ugc-ads/examples/EXAMPLES.md) |
| [ai-background-music](skills/ai-background-music/) | Turns a mood and genre brief into 2 instrumental music tracks to put under your ad or product video | Lyria 3 Pro | 43 | [2 music tracks](skills/ai-background-music/examples/EXAMPLES.md) |
| [ai-blog-featured-images](skills/ai-blog-featured-images/) | A 16:9 featured hero image and a matching social share card with the title for a blog post, from its title and summary in the blog's style | Seedream 5 Lite | 23 (2 images) | [Remote team blog post pair](skills/ai-blog-featured-images/examples/EXAMPLES.md) |
| [ai-sound-effects-for-video-ads](skills/ai-sound-effects-for-video-ads/) | Turns a scene description into 4 matching sound effects (whoosh, pop, click, ambience) for a video ad or product clip | ElevenLabs Sound Effects | 19 | [4 sound effects](skills/ai-sound-effects-for-video-ads/examples/EXAMPLES.md) |
| [ai-mood-board-generator](skills/ai-mood-board-generator/) | A visual direction for a client pitch or campaign from a brief: four style-consistent reference images plus a palette and tone note | Seedream 5 Lite | 43 (4 images and a note) | [Harbour coffee roaster board](skills/ai-mood-board-generator/examples/EXAMPLES.md) |
| [ai-social-media-graphics](skills/ai-social-media-graphics/) | One branded quote, stat or announcement post in square, portrait and story sizes, with every word approved first | Ideogram 4.5 | 57 (3 images) | [Studio opening post](skills/ai-social-media-graphics/examples/EXAMPLES.md) |
| [ai-poster-generator](skills/ai-poster-generator/) | A print-style event or promo poster with headline, date, venue and call to action spelled exactly, in two portrait layouts for client approval | Ideogram 4.5 | 38 (2 posters) | [Rooftop jazz night posters](skills/ai-poster-generator/examples/EXAMPLES.md) |
| [cgi-ad-generator](skills/cgi-ad-generator/) | A fake out-of-home CGI ad from a product photo and an idea in plain words: the product giant in a real street, two stills and a 5 second vertical video with sound | Seedance 2.5 | 175 | [Giant noodle cup in Naples](skills/cgi-ad-generator/examples/EXAMPLES.md) |
| [ai-pitch-deck-visuals](skills/ai-pitch-deck-visuals/) | Four matching 16:9 slide visuals (cover, problem, product, closing) for a client or investor deck from a short outline, no text, left side clear for titles | Seedream 5 Lite | 43 (4 slide images) | [Outdoor retailer agency pitch](skills/ai-pitch-deck-visuals/examples/EXAMPLES.md) |
| [ai-tshirt-design-generator](skills/ai-tshirt-design-generator/) | Three print-ready t-shirt and merch graphics from one theme for print-on-demand stores | Recraft V4 | 42 | [Sourdough starter tees](skills/ai-tshirt-design-generator/examples/EXAMPLES.md) |
| [ai-logo-animation](skills/ai-logo-animation/) | Animate a static logo into a 5 second sting for video intros, outros and social posts | Pixverse v6 | 45 | [Upward candle wax sting](skills/ai-logo-animation/examples/EXAMPLES.md) |
| [ai-product-color-variants](skills/ai-product-color-variants/) | One product photo into 4 colorway images: same shot, only the product color changes | Nano Banana Lite | 64 (4 images) | [A mug in four colors](skills/ai-product-color-variants/examples/EXAMPLES.md) |
| [ai-image-upscaler-for-ecommerce](skills/ai-image-upscaler-for-ecommerce/) | Upscales up to 4 low-resolution product or supplier photos per run to twice the size, product unchanged | Crystal Upscaler | 24 | [Upscales](skills/ai-image-upscaler-for-ecommerce/examples/EXAMPLES.md) |
| [Wireflow builder skill](https://github.com/wireflowINC/wireflow-skill) (advanced, API) | Build and run your own Wireflow workflows from Claude with an API key | Any | Varies | Separate repo |

<!-- catalog:end -->

Prices are Wireflow credits checked on 8 October 2026 (1 credit = US$0.01).

| ai-image-generation | ai-video-generation | product-photography |
|---|---|---|
| ![Red bicycle against a blue tiled wall](skills/ai-image-generation/examples/lisbon-bicycle-16x9.jpg) | [![Paper boat on a neon puddle, click to play](skills/ai-video-generation/examples/paper-boat-poster.jpg)](https://cdn.wireflow.ai/e95405b0-c2ab-11f1-81b3-8fc0dc6bd2a6.mp4) | ![Candle jar in a flat lay](skills/product-photography/examples/candle-flat-lay.jpg) |

All three are real outputs from the skills' Wireflow apps, 8 October 2026.

## Install

### Claude Code plugin (all skills plus the Wireflow connector)

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

Then run `/mcp`, choose `wireflow` and sign in with your Wireflow account. Skills show up as `/wireflow-skills:ai-image-generation` and so on, and Claude also picks them up from plain requests.

### skills CLI (Claude Code, Cursor, Codex, Gemini CLI and more)

```bash
npx skills add wireflowINC/skills                                 # choose skills interactively
npx skills add wireflowINC/skills --skill ai-image-generation     # one skill
```

### Manual

Copy any folder under `skills/` into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

### Connect Wireflow (CLI and manual installs)

```bash
claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp
```

Then `/mcp` to sign in. In Claude.ai or Claude Desktop, add `https://www.wireflow.ai/api/mcp` as a custom connector. The connector uses OAuth, so there is no API key to copy. Details: [Wireflow MCP connector docs](https://www.wireflow.ai/docs/mcp?ref=skill-wireflow-skills&utm_source=github&utm_medium=skill&utm_campaign=wireflow-skills).

## How every skill behaves

1. Checks that the Wireflow tools are connected. If not, it explains how to connect and still gives you a free prompt pack.
2. Plans locally: prompts, ratios, shots or scenes.
3. Shows the plan, the credit cost and your balance, and waits for your yes.
4. Calls `run_app` on its own Wireflow app, polls `get_execution`, saves results to `./wireflow-outputs/<date>/`.
5. Checks the results, reports the credits used, and offers the editable Wireflow board.

Every retry or extra variation needs a new yes.

## Pricing, plainly

Wireflow's Free plan lets you build and browse, and your first image is free when you finish setup. Running these skills after that needs a paid Wireflow plan, from US$24 a month for 1,600 credits. Credits are spent on your own account; the skills never use anyone else's.

## What these skills send and fetch

- Prompts, scene text and image URLs you provide go to Wireflow through the Wireflow MCP connector, signed in as you.
- They read your Wireflow credit balance and run status.
- They download finished files from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No API keys, no install scripts, no other services. The `scripts/` folder holds repository checks only; the skills never run it.

## For contributors

```bash
node scripts/lint-skills.mjs            # name, description, length, link tags, secrets, similarity
node scripts/lint-skills.mjs --release  # also fails while the GitHub owner placeholder is still present
claude plugin validate .
```

New skills follow the same shape: `skills/<name>/SKILL.md`, `README.md`, `skill.json` (app slug and workflow id), `reference/` and `examples/` with real outputs only.

Powered by [Wireflow, the node-based AI workflow platform](https://www.wireflow.ai/features/best-node-based-ai-workflow-platform?ref=skill-wireflow-skills&utm_source=github&utm_medium=skill&utm_campaign=wireflow-skills). MIT licensed, see [LICENSE](LICENSE).
