---
type: Observation
title: Art sheet splitting skill loaded for production artwork
description: Retrieved the art-sheet-splitting skill covering per-item SVG export and screenshot-based splitting.
resource: agentmemory://observation/obs_mxi4fu0u_23344660ad7f
tags: ["art sheet splitting", "per-item production SVG export", "pixel profile grid detection", "PIL image rotation and masking", "data URI SVG embedding", "contact sheet verification", "effective DPI calculation", "observation"]
timestamp: 2026-12-10T22:21:15.582582+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

The agent loaded the art-sheet-splitting skill to guide production-ready splitting of artwork sheets into per-item files. The skill emphasizes using cut-file geometry and scanline pixel profiles rather than visual estimation, then emitting self-contained SVG files and verifying them with a contact sheet. Its pitfalls cover filename Unicode, UI overlays, effective DPI, and missing Python imports.

## Facts
- The skill art-sheet-splitting is for splitting a sheet of artwork into one production file per item, such as memory tiles, cards, stickers, decals, inlays, or badges.
- Physical geometry must come from the CUT file, not the print art; for example tiles.svg gives 40 x 62.3 mm per tile, and raster aspect can be unreliable so art is scaled into the known canvas.
- Find the grid with pixel profiles: threshold dark pixels with mean(axis=2) < 100, sum per column and row, and group runs more than about 4 px apart; adjacent items produce pairs of lines and the outer line of each pair bounds the item.
- Confirm with a scanline through a row middle using runs(dark[y, :]) to get every column edge at once.
- Crop, rotate upright, mask the border, and trim; Image.Transpose.ROTATE_270 is 90 degrees clockwise in PIL and is used when printed names read bottom-to-top; use a rounded-rect mask inset a few px and trim to the non-white bbox.
- Fit items with one uniform scale for all items, centred, with a fixed margin.
- Emit self-contained SVGs with width and height in mm, viewBox in mm, a white rect, and an image data URI using xlink:href with data:image/png;base64 so each file stands alone.
- Verify by parsing each SVG as XML, asserting the declared mm size, and building a contact sheet checked item by item against printed names.
- macOS screenshot filenames contain U+202F narrow no-break space before AM/PM; a literal typed path can fail with No such file or directory while refs/*.png globs fine, so use a glob or repr the name and never retype it.
- Printed names are ground truth for filenames because vision row/column counts can be off by one; scanline runs settle it.
- UI overlays baked into screenshots can include selection handles as a white disk with pale ring, detected as small colour blobs and filled by nearest-neighbour inpainting only for items whose art does not contain that color; never run it on the blue peacock to fix the bull, and flag items with visible patches rather than claiming they are clean.
- State effective resolution with dpi = 25.4 / (mm per px); an editor screenshot at 40 percent zoom lands around 140-180 dpi, report it and recommend a real export for production instead of silently upscaling.
- Check imports before depending on them; scipy and cv2 are frequently absent.

## Concepts
- art sheet splitting
- per-item production SVG export
- pixel profile grid detection
- PIL image rotation and masking
- data URI SVG embedding
- contact sheet verification
- effective DPI calculation

_Importance: 4 · Confidence: 1_
