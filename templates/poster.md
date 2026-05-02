# Template: Poster

Use this template when the user asks for a poster, poster-style slide, one-page research summary, conference poster preview, graphical abstract poster, or a single dense summary page.

## Output

Create one high-resolution 16:9 poster-style image by default and package it as `outputs/poster.pptx`. Save the accepted image as `images/poster_01.png`. If the user asks for a print poster size, keep the same source folder contract but report that GPT Image 2 size constraints may require a 16:9 digital poster or a later external print-layout pass.

## Structure

Use a single title, one central idea figure, two to four evidence panels, and a compact takeaway band. Do not use a marketing hero. Do not create section divider pages. A poster can be information-dense, but it still needs a clear reading path.

## Visual Rules

Use a white academic background, light panel fills, thin rules, and readable labels. Preserve original plots and equations when they are supplied. If no real figures are supplied, use a clean scientific schematic instead of decorative imagery.

## Packaging Command

```bash
node "$PPT_IMAGE_SKILL_DIR/scripts/pack_image_deck.mjs" \
  --images /absolute/path/to/slides/<deck>/images/poster_01.png \
  --out /absolute/path/to/slides/<deck>/outputs/poster.pptx \
  --contact-sheet /absolute/path/to/slides/<deck>/outputs/contact_sheet.png
```
