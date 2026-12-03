# AI Logo Animation for Claude Code

| First frame (the logo as sent) | At 1 second (click to play the clip) |
|---|---|
| ![Tavrin Candle Co. logo on cream, the first frame of the clip](examples/tavrin-first-frame.jpg) | [![Amber candle wax climbing upward into the Tavrin logo, click to play](examples/tavrin-wax-rises-poster.jpg)](https://cdn.wireflow.ai/d59b43e0-edfc-11f1-a573-7b2633140d18.mp4) |

*One run: melted candle wax flows upward, against gravity, into the logo of an invented candle brand. Made with this skill on 2 Dec 2026 with Pixverse v6 for 45 credits. Inputs, receipt and honest notes in [examples](examples/EXAMPLES.md).*

AI logo animation for agencies, designers and small brands, run from Claude Code. Give Claude a logo image and a word or two about the brand. Claude picks a motion style that keeps the mark readable, matches the backdrop to your logo file, quotes the credits and waits for your yes. One Wireflow app run turns the logo into a 5 second sting for a video intro, an outro or a social post, and Claude checks the last frame before handing over the MP4.

No Wireflow connection? Claude still writes motion briefs and a keep-the-logo rule you can paste into any image-to-video tool.

## Try it

```text
Animate our logo for the end of our YouTube videos:
https://example.com/logo-on-white.png. Calm and premium, nothing flashy.
```

Also triggered by: "logo intro", "logo reveal for a client", "brand sting for Reels", "animate this logo", "moving logo for a pitch deck".

## How to install

```text
/plugin marketplace add wireflowINC/skills
/plugin install wireflow-skills@wireflow
```

The plugin brings the Wireflow skills and the connector; then run `/mcp` → `wireflow` → sign in.

Only this skill: `npx skills add wireflowINC/skills --skill ai-logo-animation`, or copy `skills/ai-logo-animation` into `~/.claude/skills/`, then add the connector with `claude mcp add --transport http wireflow https://www.wireflow.ai/api/mcp` (Claude.ai and Desktop: custom connector, same URL).

## Works with

- **Claude Code**: the skill is built for it. Install the plugin or use the skills CLI.
- **Claude.ai and Claude Desktop**: add Wireflow as a custom connector. With no shell you get the video link instead of a saved file.
- **Cursor, Codex and other agents that read `SKILL.md`**: the skills CLI can install it there. Rendering needs that agent connected to the Wireflow MCP server, and we have not tested those agents ourselves.

## Credits

| What | Credits |
|---|---|
| Motion style, inputs, quote | 0 |
| One logo sting (5 s, 720p) | 45 (Pixverse v6, 9 a second; the test charged 45) |
| Two styles for a client to pick from | 90, quoted before anything runs |

Wireflow's Free plan lets you build and browse and includes a first image after setup. Video needs a paid plan, from US$24 a month.

## Good to know

- The clip starts on your logo file, so the file sets the shape: a square logo gave a square 960x960 clip in our test. Put the logo on a 16:9 canvas for a YouTube intro, or 9:16 for Reels.
- Use a logo on a solid background with space around it. Transparent PNGs were not tested.
- The model can bend the mark mid-clip. In the test the wax coated the logo's arch at 1 second. Check the last frame before you publish.
- The app asks for a clip without sound. Add your own sting sound in an editor.

## What it sends and fetches

- Your logo URL and the two text inputs go to Wireflow through the Wireflow MCP connector (`run_app`), signed in as you. Local files go up through the connector's upload link.
- The MP4 downloads from `cdn.wireflow.ai` into `./wireflow-outputs/`.
- No keys, no scripts, no other services.

## FAQ

### How much does one logo animation cost?

45 Wireflow credits per clip: Pixverse v6 at 9 credits a second for 5 seconds. The test run on 2 Dec 2026 charged exactly 45. Planning and the quote are free, and Claude waits for your yes.

### Do I need a Wireflow account?

Yes, to render: a Wireflow account on a paid plan with credits, connected through the Wireflow MCP connector, which signs in without keys. Without it you still get written motion briefs.

### Which model animates the logo?

Pixverse v6, image-to-video, at 720p. Your logo is the first frame and the app adds fixed rules that keep the mark, colors and spelling as drawn and bring the logo to rest in the last second.

### Will my logo stay exactly the same?

It starts exactly the same, because your file is the first frame. During the motion the model can change parts of it; in our test the amber wax coated the arch for a moment. Claude checks the frames and names any change, and a re-render is quoted before it runs.

### Where does the file go?

To `./wireflow-outputs/<date>/logo-sting-<style>.mp4`, with the CDN link in the report.

## In this folder

- `SKILL.md`: the procedure.
- `reference/logo-motion-guide.md`: six motion styles, which brand fits which, background tips and the free written version.
- `examples/`: the real run, its first frame and a frame at 1 second.

Built on the [Wireflow AI video workflow](https://www.wireflow.ai/features/ai-video-workflow?ref=skill-ai-logo-animation&utm_source=github&utm_medium=skill&utm_campaign=ai-logo-animation) with [Wireflow node based video generation](https://www.wireflow.ai/node-based-video-generation?ref=skill-ai-logo-animation&utm_source=github&utm_medium=skill&utm_campaign=ai-logo-animation). MIT licensed; renders use your Wireflow credits.
