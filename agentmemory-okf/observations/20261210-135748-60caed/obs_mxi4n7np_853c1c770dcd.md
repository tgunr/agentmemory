---
type: file_write
title: Created print-layer production guide
description: Wrote references/print-layers.md with rules for physical print artwork, resolution, fonts, and verification.
resource: agentmemory://observation/obs_mxi4n7np_853c1c770dcd
tags: ["print-layer production workflow", "physical dimensions from cut files", "300 dpi output", "SVG and DXF artwork", "Pillow/PIL image rendering", "font fitting and manual letter-spacing", "print-ready verification", "Browser Demos Pretext", "file_write"]
timestamp: 2026-12-10T22:26:59.845556+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 6
confidence: 1
---
# Summary

The agent wrote a reference guide for producing print-ready layers for physical products, emphasizing cut-file-derived dimensions, 300 dpi output, separate print and cut files, palette sampling, trim margins, and visual verification. It also included practical font handling and common print pitfalls, plus a patch inserting a Browser Demos (Pretext) note.

## Facts
- Document covers print layers for physical products such as box tops, tile faces, labels, and tags for UV printing, sublimation, or laser engraving.
- Physical dimensions must come from the cut SVG/DXF file, never from screen art; scale artwork into the known canvas in mm.
- Default production resolution is 300 dpi, with px_per_mm = 300/25.4 (11.811) and pixel size calculated as rounded mm times px_per_mm; save with dpi=(300, 300).
- Keep print and cut as separate files: print layers carry no cut lines and cut files carry no art, with a header comment stating this.
- Sample colors from user reference art by quantizing the image and taking modal colors; do not invent palette values.
- Include a trim margin of about 3 mm from edges to protect against fold and trim tolerances.
- Emit a print PNG plus a self-contained SVG wrapper using a base64 PNG, mm width/height, and an mm viewBox; the PNG is for the printer and the SVG for editors.
- Verify visually and at 100 percent, checking smallest text at true scale; a 2 mm caption may look legible on screen at 4x but fail in print.
- Font handling notes that system fonts are stand-ins unless the user supplies the real font, says so in handoff, Pillow lacks letter-spacing so track characters manually, and auto-fits headlines by binary search against target pixel width.
- Anchor text with anchor='mm' for true centering rather than eyeballing measurements; guidance includes a tracked-draw helper and a fit function.
- Pitfalls include hierarchy before decoration, avoiding heavy full-bleed colored bands on side panels by using one solid field with reversed text, flagging readability of rule/copy text instead of silently rewriting user copy, and not upscaling screenshots into print-ready art without checking effective dpi.
- A patch added a Browser Demos (Pretext) section referencing references/pretext.md and creative browser demos using @chenglou/pretext.

## Concepts
- print-layer production workflow
- physical dimensions from cut files
- 300 dpi output
- SVG and DXF artwork
- Pillow/PIL image rendering
- font fitting and manual letter-spacing
- print-ready verification
- Browser Demos Pretext

## Files
- `references/print-layers.md`

_Importance: 6 · Confidence: 1_
