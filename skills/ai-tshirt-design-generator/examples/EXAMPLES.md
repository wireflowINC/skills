# Real run

One run of this skill's Wireflow app (`skill-ai-tshirt-design-generator`: Run any LLM with Claude Haiku 4.5, then three Recraft V4 nodes at portrait 3:4) on 1 December 2026. The files here are JPG copies of the originals at the same 896x1216 size; the originals are webp files on the Wireflow CDN.

## Inputs

- `theme`: Merch drop for a small sourdough bakery. The strange idea: the bakers treat their sourdough starter like a pet dog, a bubbling glass jar of starter walked on a leash, fed on schedule, napping in a dog bed. Optional slogan: "Feed Me At 6AM".
- `style`: Retro 1970s screen-print look: chunky rounded shapes, light halftone shading, thick outlines, friendly and a little silly.
- `colors`: Toasted crust brown #8B4A1C, warm wheat #E8B85C, flour white #FFF8EC, ink black #1E1A17, on a cream background #F6EFE3. Four ink colors at most.
- `audience`: Bakery regulars and home bakers aged 25 to 45 who buy a shirt as a souvenir and a joke about their own starter.

## Outputs

| Design | Picture | Original |
|---|---|---|
| 1 (896x1216) | ![Cartoon sourdough starter jar walking on a red leash above the slogan Feed Me At 6AM](starter-tee-1-feed-me.jpg) | https://cdn.wireflow.ai/e12b58c0-ed35-11f1-87ab-41b2b7e68f36.webp |
| 2 (896x1216) | ![Starter jar in sunglasses lounging in a bread-shaped dog bed inside circular lettering](starter-tee-2-dog-bed.jpg) | https://cdn.wireflow.ai/e08f66e0-ed35-11f1-87ab-41b2b7e68f36.webp |
| 3 (896x1216) | ![Three stacked glass starter jars with dog bones around them and bubbly lettering](starter-tee-3-jar-stack.jpg) | https://cdn.wireflow.ai/e12d0670-ed35-11f1-87ab-41b2b7e68f36.webp |

- Execution: `f6bb662d-7a22-470e-b1d7-3e687686fb29`
- Credits: 40. The account balance went from 881 to 841. The credit history shows 13 for each Recraft V4 image and 1 for the brief step.
- Time: under a minute.

Honest notes: design 1 is the strongest. It shows the strange idea at a glance (a grinning starter jar walking itself on a red leash), and the slogan "Feed Me At 6AM" is spelled exactly as given. The leash is red, which was not one of the four inks, so a screen printer would need a fifth color or a swap to brown. Design 2 puts the jar in sunglasses in a bread-shaped dog bed and wraps it in "Chillin' in the dog bed", a phrase nobody asked for. Design 3 stacks three jars with dog bones and adds "Silly Dogs". The print rules say only one design may carry the slogan, but Recraft V4 added lettering to the other two anyway; that is why the skill checks every design for extra words. All three sit on a flat off-white background with no shirt or frame, and the halftone shading in designs 1 and 3 will need a printer who can hold fine dots. This is the only test so far: one theme, one run.

The run used the Wireflow Apps API (`POST /api/v1/apps/skill-ai-tshirt-design-generator/execute`), the same code path as the MCP `run_app` tool.
