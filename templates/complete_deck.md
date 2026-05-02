# Template: Complete Deck

Use this template when the user asks for a full PPT, report deck, conference talk, paper presentation, group meeting deck, or slides from a document/project folder.

## Output

Create a complete image-native PPTX deck under `slides/<slug>_<timestamp>/outputs/deck.pptx`. Also create `outputs/contact_sheet.png` and `outputs/proofsheet.pptx` unless the user asks for final deck only.

## Structure

Use one cover slide and no section divider slides unless the user explicitly asks. For a research report, prefer 10 to 18 slides. For a short update, prefer 5 to 8 slides. For a conference talk, prefer 12 to 20 slides.

The default story order is: title and claim, problem, gap, key idea, method overview, mechanism, evidence, limitations, conclusion. Merge or split these roles according to the source material; do not force a weak section.

## Visual Rules

Every slide must have exactly one main message. Keep visible text below 60 words per slide. Use source figures directly when exact data or author intent matters. Use agent-generated visuals for conceptual transitions, method overviews, and summary diagrams.

## Packaging Command

After accepted images exist, package with:

```bash
node "$PPT_IMAGE_SKILL_DIR/scripts/pack_image_deck.mjs" \
  --images /absolute/path/to/slides/<deck>/images/slide_*.png \
  --out /absolute/path/to/slides/<deck>/outputs/deck.pptx \
  --contact-sheet /absolute/path/to/slides/<deck>/outputs/contact_sheet.png \
  --proofsheet-pptx /absolute/path/to/slides/<deck>/outputs/proofsheet.pptx
```
