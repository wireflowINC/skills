# Real run

One run of this skill's Wireflow app (`skill-ai-pitch-deck-visuals`: Run any LLM with Claude Haiku 4.5, then four Seedream 5 Lite nodes at landscape 16:9) on 4 November 2026. The files here are downscaled to 1280 px wide; the originals are on the Wireflow CDN.

## Inputs

- `deck_outline`: Agency new business pitch to Alder Trail, a regional outdoor gear shop chain that wants to win younger weekend hikers back from online stores. Cover: the agency idea, Weekends Start Here. Problem: young city people want to get outside but feel lost in big gear shops and buy online instead. Product: the campaign, in-store weekend trail starter sessions where staff fit boots and plan a first route. Closing: a full trailhead car park on a bright Saturday morning, the result the client wants.
- `brand_style`: Bright natural photography with a light film grain, crisp early morning light, forest green (#2F5D50), stone grey (#C9C5BA) and a sunrise orange accent (#F28C38), fresh and optimistic, never extreme sports or macho.
- `audience`: The marketing director and founder of the retail chain, seeing the agency pitch in a meeting room.

## Outputs

| Slide | Picture | Original |
|---|---|---|
| 1 Cover (3416x1920) | ![Muddy hiking boots on a wooden cabin bench below a sunlit window](trail-pitch-1-cover.jpg) | https://cdn.wireflow.ai/32a3d280-d801-11f1-90c2-1f8b6d87743d.jpg |
| 2 Problem (3072x1728) | ![Young man looking lost in front of tall warehouse shelves of outdoor gear](trail-pitch-2-problem.jpg) | https://cdn.wireflow.ai/49391280-d801-11f1-90c2-1f8b6d87743d.jpg |
| 3 Product (3416x1920) | ![Shop assistant and a young hiker smiling over a trail map in a wooden cabin](trail-pitch-3-product.jpg) | https://cdn.wireflow.ai/4ecb4fb0-d801-11f1-90c2-1f8b6d87743d.jpg |
| 4 Closing (3416x1920) | ![Hikers unpacking gear beside cars in a gravel trailhead car park at sunrise](trail-pitch-4-closing.jpg) | https://cdn.wireflow.ai/494372c0-d801-11f1-90c2-1f8b6d87743d.jpg |

- Execution: `61dbc125-723b-4161-9a4a-5ef0f2b3e13a`
- Credits: 43. The account balance went from 5,125 to 5,082.
- Time: a little over a minute. Slide 1 finished first, then the other three.

Honest notes: the cover and the closing slide do what a deck needs, with the subject on the right and a plain wooden wall or misty sky on the left for a title. The problem slide holds its left side mostly clear, but the setting is a warehouse rather than a shop floor, and the light is cooler and greyer than the other three. The product slide leaned too hard on slide 1: it reuses the same cabin wall and window, and the two people fill the left side, so a title would need a gradient behind it. The customer there also reads as a teenager rather than a young adult. The trail map carries small letter-like marks, and the car number plates in slide 4 have smudged marks; both are the places the no-text rule slipped. The orange accent shows up in the light and one jacket; the forest green is mostly in the trees and a hoodie. This is the only test so far: one outline, one run, so we can't say how often the left-side space holds.

The run used the Wireflow Apps API (`POST /api/v1/apps/skill-ai-pitch-deck-visuals/execute`), the same code path as the MCP `run_app` tool.
