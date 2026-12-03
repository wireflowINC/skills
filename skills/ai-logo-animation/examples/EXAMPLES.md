# Real run

One run of this skill's Wireflow app (`skill-ai-logo-animation`: Pixverse v6 image-to-video, 5 seconds, 720p, no audio requested) on 2 December 2026. The pictures here are frames taken from the clip; the clip itself is on the Wireflow CDN.

## Input

Tavrin Candle Co. is an invented brand, drawn for an earlier example so the repo holds no real company's logo.

- `logo`: https://cdn.wireflow.ai/uploads/api/3/a1c4180a-14c7-4d2c-a8a2-9b23c9643b9f.png
- `motion_style`: Warm melted amber candle wax drips UPWARD from the bottom of the frame, against gravity, in slow glossy drops that climb into the arch of the logo and gather into the flame shape, which then lights with a small real flickering glow. A soft warm light sweep follows across the TAVRIN wordmark. Calm, cozy, a little magical. The camera pushes in very slowly, and the logo holds still for the last second.
- `background_color`: Warm cream #F4EDE1, matching the logo file.

The strange idea: candle wax that flows up instead of down, so the candle brand's logo looks like it is being poured into place in reverse.

## Output

| Moment | Frame |
|---|---|
| First frame (0 s) | ![Tavrin Candle Co. logo on cream, the opening frame of the clip](tavrin-first-frame.jpg) |
| At 1 second | ![Amber candle wax climbing upward into the Tavrin logo arch](tavrin-wax-rises-poster.jpg) |

- Clip: https://cdn.wireflow.ai/d59b43e0-edfc-11f1-a573-7b2633140d18.mp4 (960x960)
- Execution: `ef8edafa-4222-4cb3-9459-eb0e03f10e60`
- Credits: 45. The account balance went from 555 to 510, the list price for 5 seconds of Pixverse v6.

Honest notes: the strange idea reads at a glance. By 1 second a stream of amber wax is climbing up from the bottom edge where the gold underline was, a drip hangs from the T, and the top of the arch has turned into glossy amber wax. That last part is a change to the logo itself: the arch is oxblood in the original. TAVRIN and CANDLE CO. are still spelled correctly at 1 second. The app was set to 16:9, but the clip came out square, the same shape as the logo file. We looked only at the frames at 0 and 1 second, so this example does not show whether the arch returns to oxblood by the end; that is why the skill tells Claude to check the last frame. This is the only test so far: one logo, one run.

The run used the Wireflow Apps API (`POST /api/v1/apps/skill-ai-logo-animation/execute`), the same code path as the MCP `run_app` tool.
