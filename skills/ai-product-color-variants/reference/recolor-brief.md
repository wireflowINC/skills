# Recolor brief

Everything needed to get colorway images from one product photo. The color notes plug into this skill's Wireflow app (`color_1` to `color_4`), and the prompt in part 4 works in any image editor that takes a reference photo.

## 1. Photo checklist

- One product, whole, nothing cut off at the edges.
- Plain light background and soft even light. Hard colored light tints every colorway.
- A mid-tone color photographs best as a source. From black or pure white, the model has little shading to keep, and results look flat or painted.
- True color: no filter, correct white balance.
- Sharp enough to see seams, texture and any print.
- The angle you want in the listing. Every colorway copies it.

## 2. Color note template

One note per colorway, in this order:

> <Store color name>, <a short plain description>. Hex <#RRGGBB> if you have it. Changes: <the parts that take the color>. Stays: <parts that keep their current color>.

Examples:

- `Sage green, soft and slightly grey. Hex #9CAF88. Changes: body, handle and inside glaze. Stays: the raw cream foot ring.`
- `Midnight navy, a deep dark blue. Hex #1F2A44. Changes: the upper. Stays: white sole, white laces, black logo.`
- `Coral, a warm pink-orange. Changes: the shell. Stays: black zip and pull, silver buckle.`
- `Two-tone: forest green body with a cream lid.`

What works: solid colors, two-tone splits, simple stripes or bands, metallic or neon finishes named plainly.
What does not: detailed prints, new logos, text, photos on the product. The model redraws those and they drift.

## 3. Which colors to test

- Colors already in stock first, so every variant in the listing has a matching image.
- Then one or two colors under consideration, to show customers or a supplier before ordering.
- Seasonal swaps: muted earth tones for autumn, pastels for spring, deep jewel tones for the holidays.

## 4. Prompt for any image editor

Attach the product photo and send:

> Edit the reference product photo and change only the color of the product to: <color note>. Keep everything else exactly as it is: the same shape, size and position in the frame, the same camera angle and crop, the same light, highlights and shadows, the same background, the same material finish and texture, and every logo, label and printed text as it reads. Do not add or remove anything. Photorealistic ecommerce product photo with no color cast on the background.

Run it once per color.

## 5. Result checklist

- Shape, size and framing match the original.
- Background and shadows match and carry none of the new color.
- Finish matches: matte, gloss, texture.
- Logos and text are unchanged and readable.
- Parts meant to stay kept their color.
- The color is close to the store's swatch. Check against a physical sample before listing.
