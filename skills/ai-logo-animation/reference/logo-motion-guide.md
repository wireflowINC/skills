# Logo motion guide

Briefs for a 5 second logo sting where the logo image is the first frame. Copy one, then fill the parts in angle brackets. They work in this skill's Wireflow app and in any image-to-video tool that takes a start frame.

Every brief follows one pattern: what moves, where it moves (around the logo, not inside it), and how the clip ends. The last line always brings the logo back to rest so the final second can be used as a hold frame.

## Motion styles

**Light sweep (safe default)**
> A soft band of `<warm / cool / white>` light glides across the logo from left to right, a faint glow lingers on the mark, the camera stays still, and the logo holds still for the last second.

**Particles gather**
> Fine `<gold / silver / brand color>` particles drift in from the edges, swirl once around the logo and fade into it, a short glow pulses outward, and the logo holds still for the last second.

**Ink bloom**
> `<Brand color>` ink blooms outward from behind the logo across the backdrop like ink in water, then clears back to the plain backdrop, and the logo holds still for the last second.

**Slow push-in**
> The camera pushes in very slowly toward the logo with a gentle soft shadow shifting under it, nothing else moves, and the logo holds still for the last second.

**Glitch pop**
> Two quick digital glitch flickers in `<accent color>` shake the frame at the start, the image snaps clean, a short light flash passes over the mark, and the logo holds still for the last second.

**Material moment**
> The mark catches light as if made of `<brushed metal / glass / neon tube / paper>`, a highlight travels along its edges, a soft reflection settles on the backdrop, and the logo holds still for the last second.

## Which style for which brand

| Brand feel | Style that fits | Watch for |
|---|---|---|
| Calm, premium, craft | Light sweep, slow push-in | Very little motion; ask for a little more if it feels static |
| Tech, gaming, events | Glitch pop, particles | Letters jittering into wrong shapes |
| Beauty, food, lifestyle | Ink bloom, material moment | Color washing over the mark and staying |
| Agencies showing a client | Light sweep first, one bolder style second | Two runs: quote both |

## Background color

The clip opens on your logo file, so its background is already in the first frame. Write the same color in `background_color` (with a hex code if you have it). A different color makes the model change the backdrop during the clip, which often drags color into the logo too.

## The free version (no Wireflow connection)

Without the connector you can still hand over:

1. Two motion briefs from the list above, filled in for the brand.
2. The background color line.
3. The keep-the-logo rule to paste in front of either brief in any image-to-video tool:

> Five second logo sting. The clip opens on the logo exactly as in the image. Keep the logo exactly as drawn: same mark, shapes, colors and lettering, every word spelled as in the image. Motion happens around the logo. By the final second the logo is centred, sharp and still.

## Before you render

- The logo file: centred, with clear space on every side, on a solid background. A logo that fills the frame leaves no room for motion.
- The shape of the file decides the shape of the clip in our test: square in, square out. For a 16:9 intro, place the logo on a 16:9 canvas first.
- No new words in the brief. A tagline in the prompt tends to get drawn into the clip with spelling mistakes; add text later in an editor.
- One idea per clip. Two effects in five seconds look busy.
