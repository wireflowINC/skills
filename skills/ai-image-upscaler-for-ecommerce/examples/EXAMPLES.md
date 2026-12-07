# Real run

One batch of four photos upscaled by this skill's Wireflow app (`skill-ai-image-upscaler-for-ecommerce`, Crystal Upscaler, 2x, creativity 0) on 3 December 2026. The images here are downscaled to 1280 pixels for GitHub, and the full-size files are on the Wireflow CDN. Slurple and Tavrin are made-up brands, and all four inputs were themselves made in Wireflow earlier.

## The odd one

The fourth photo is a house-sized Slurple noodle cup parked in a Naples street, taken from the cgi-ad-generator example. It sits in the batch to show that the upscaler leaves a scene alone: the people, washing lines and scooters stay where they were, and every word on the cup stays the same.

## Inputs and outputs

| Slot | Input | Output | Result |
|---|---|---|---|
| 1 | 768x1024 PNG noodle cup packshot, https://cdn.wireflow.ai/openai-image-4fde439b-2f42-4a23-89be-ce1d2b32afe1.png | 1536x2048 JPEG, https://cdn.wireflow.ai/0378cde0-eec6-11f1-b555-030239f1c457.jpg | ![Upscaled purple Slurple noodle cup packshot with the foil lid peeled back](noodle-cup-upscaled.jpg) |
| 2 | 1024x1024 JPEG candle on a stone shelf, https://cdn.wireflow.ai/gemini-f010eda6-fd25-4a94-98ae-59581dc1f234.jpg | 2048x2048 JPEG, https://cdn.wireflow.ai/05ef4c20-eec6-11f1-b555-030239f1c457.jpg | ![Upscaled amber Tavrin candle jar burning on a stone shelf beside its wooden lid](candle-upscaled.jpg) |
| 3 | 1024x1024 PNG serum bottle on stone, https://cdn.wireflow.ai/9d3be4a0-c2a0-11f1-a0d0-9fb19b0b815f.png | 2048x2048 JPEG, https://cdn.wireflow.ai/04c6d1b0-eec6-11f1-b555-030239f1c457.jpg | ![Upscaled frosted serum bottle with a white dropper on a pale stone ledge](serum-upscaled.jpg) |
| 4 | 1152x2048 PNG giant cup in Naples, https://cdn.wireflow.ai/openai-image-6be35d28-7ccd-428d-be48-9fee48f30148.png | 2304x4096 JPEG, https://cdn.wireflow.ai/055974c0-eec6-11f1-b555-030239f1c457.jpg | ![Upscaled street scene with a giant purple noodle cup between old Naples buildings](giant-cup-naples-upscaled.jpg) |

## Receipt

- Execution: `7d220e97-d98e-40df-800f-68b6b07c63fa`, COMPLETED. The four upscales finished 9 to 13 seconds after the start.
- Credits: 24. Wireflow's credit history shows four "Clarityai Crystal Upscaler" charges of 6, and the balance fell 9,508 to 9,484. The price was 6 for every photo, from the 0.8 megapixel packshot to the 2.4 megapixel street scene.
- The run went through the Wireflow Apps API (`POST /api/v1/apps/skill-ai-image-upscaler-for-ecommerce/execute`), the same code path as the MCP `run_app` tool.

## One photo, empty slots

A second run sent only `product_photo_1` (a 1024x1024 candle photo, https://cdn.wireflow.ai/gemini-07cc353c-e6b0-42ad-bd74-f49c5dd07e62.jpg). Execution `6b8daaca-a4c5-4904-8279-2852aa87e0d6` returned the upscaled photo (https://cdn.wireflow.ai/20eb41a0-eec6-11f1-b555-030239f1c457.jpg) and charged 6, but its status was FAILED with "Image Url is empty. Upload one in the node or connect an image node." because slots 2 to 4 were empty. SKILL.md tells Claude to expect this and take the outputs.

## What we checked

- Sizes: every output is exactly twice the source's width and height.
- Content: the Slurple and Tavrin labels, "instant noodles" and the cup's wave line are unchanged; nothing was added or removed in the street scene.
- Every output is a JPEG, including the three PNG inputs.

## What went wrong

- On the candle, the small "CANDLE CO." line under the brand name ends in a mark that looks like a colon. We did not compare it pixel by pixel with the source, so we cannot say whether the upscale changed it.
- We checked the outputs by eye only, with no side by side against the sources at 100%, so small texture changes on surfaces would not have been caught.
