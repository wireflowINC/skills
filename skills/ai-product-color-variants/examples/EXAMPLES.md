# Real run

One run of this skill's Wireflow app (`skill-ai-product-color-variants`, four Nano Banana Lite edits) on 2 December 2026.

## Input photo

A matte terracotta stoneware mug on white. To keep the repo free of anyone else's product photos, the mug was itself generated in the bulk-image-generation skill test (Flux Pro Ultra, execution `9fbb1c0b-0a22-48da-93fa-48dca7a16121`): https://cdn.wireflow.ai/a7492500-c2d4-11f1-9e92-2dd4e060cd9a.jpg

## Inputs

- `product_photo`: the URL above
- `color_1`: Sage green, soft and slightly grey, like dried sage leaves. Inside glaze too.
- `color_2`: Midnight navy, a deep dark blue. Inside glaze too.
- `color_3`: Butter yellow, a pale warm pastel yellow. Inside glaze too.
- `color_4`: Hi-vis safety yellow like a road worker vest, with two horizontal reflective silver bands around the body. Handle in the same hi-vis yellow.

The fourth color is the odd one on purpose: a mug dressed as a safety vest, to see whether a two-tone pattern holds the shot as well as a plain color does.

Execution: `7327f9f8-34e8-4992-a6f1-c54500573ef7`. Credits: 64 for the four images, 16 each (account balance 510 before, 446 after).

## Results

All four are 1024x1024 JPEGs, shown here as delivered.

| Color | Image | Original |
|---|---|---|
| Sage green | ![Terracotta mug recolored sage green on a white background](mug-sage-green.jpg) | https://cdn.wireflow.ai/gemini-a11373f1-7679-4c49-b6fe-4efffe4c992a.jpg |
| Midnight navy | ![The same mug recolored midnight navy on a white background](mug-midnight-navy.jpg) | https://cdn.wireflow.ai/gemini-6e280707-bf02-4901-b716-c7a997583ece.jpg |
| Butter yellow | ![The same mug recolored pale butter yellow on a white background](mug-butter-yellow.jpg) | https://cdn.wireflow.ai/gemini-738c1df0-bf79-48a7-a280-03896e165dca.jpg |
| Hi-vis safety yellow | ![The same mug in neon safety yellow with two silver reflective bands](mug-hi-vis-safety-yellow.jpg) | https://cdn.wireflow.ai/gemini-fe6cce7f-81d9-43c6-8ca5-2f83de3cf74c.jpg |

Honest notes: in all four the mug keeps its rounded body, loop handle, angle, matte finish, soft shadow and plain white background, and the background picked up no color. The raw cream foot ring stayed cream in the three plain colors, which is right for stoneware; it was not mentioned in the notes, so it was luck as much as the rules. The notes gave no hex codes, so the four colors are the model's reading of each name. In the hi-vis mug the upper silver band reads darker grey than the lower one, so the two bands do not match, and the foot ring is now a thin white line. Each of these is the kind of miss the skill's inspection step names before delivery.

The run used the Wireflow Apps API (`POST /api/v1/apps/skill-ai-product-color-variants/execute`), the same code path as the MCP `run_app` tool.
