# Template: System Architecture Diagram

Use this template when the user asks for a single system architecture diagram, method pipeline, model overview, software stack diagram, experimental workflow figure, or one-slide technical schematic.

## Output

Create one 16:9 architecture image and package it as a one-slide PPTX. Save the image as `images/architecture_01.png` and the deck as `outputs/architecture_diagram.pptx`.

## Structure

The diagram must expose modules, data flow, control flow, and outputs. Use left-to-right flow for pipelines, top-to-bottom flow for layered stacks, and center-out flow only when there is a real hub mechanism. Every arrow source and target must be specified in the prompt. Avoid unlabeled arrows.

## Visual Rules

Use flat vector-like rendering, restrained color, and enough whitespace for scanning. Preserve exact module names from the source. Keep labels short. If formulas are needed, include at most one core formula and place it in a dedicated small panel rather than inside an arrow.

## Prompt Addendum

Add this section to the slide prompt:

```text
Architecture contract:
Modules:
- [module name] -> [role]
Connections:
- [source] -> [target], label "[exact label]"
Inputs:
- [input name]
Outputs:
- [output name]
Forbidden:
- no unlabeled arrows
- no invented modules
- no duplicated labels
```

## Packaging Command

```bash
node "$PPT_IMAGE_SKILL_DIR/scripts/pack_image_deck.mjs" \
  --images /absolute/path/to/slides/<deck>/images/architecture_01.png \
  --out /absolute/path/to/slides/<deck>/outputs/architecture_diagram.pptx \
  --contact-sheet /absolute/path/to/slides/<deck>/outputs/contact_sheet.png
```
