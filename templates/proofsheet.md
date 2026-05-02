# Template: Proofsheet

Use this template when the user asks for a proofsheet, visual proof, slide overview, quality review deck, thumbnail review, or a compact PPTX for checking an image-native deck.

## Output

Create `outputs/proofsheet.pptx` from existing accepted slide images. Create `outputs/contact_sheet.png` when a static PNG overview is also useful. Do not regenerate slide images unless the user asks for corrections.

## Structure

Use thumbnail pages with 3 columns and 2 rows by default. This preserves readability and avoids hiding layout errors. For decks longer than 24 slides, use 4 columns and 3 rows only if the user wants a compact single-file overview.

Each thumbnail must show the slide image and a small index label. The proofsheet is for review, not presentation. Do not add analysis text over the thumbnail.

## Packaging Command

```bash
node "$PPT_IMAGE_SKILL_DIR/scripts/pack_image_deck.mjs" \
  --images /absolute/path/to/slides/<deck>/images/slide_*.png \
  --contact-sheet /absolute/path/to/slides/<deck>/outputs/contact_sheet.png \
  --proofsheet-pptx /absolute/path/to/slides/<deck>/outputs/proofsheet.pptx
```
