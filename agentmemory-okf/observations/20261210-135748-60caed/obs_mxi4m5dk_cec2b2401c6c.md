---
type: file_edit
title: Updated art-sheet-splitting skill with scanline guidance
description: Skill patch clarifying border detection and filename/crop-bound reliability
resource: agentmemory://observation/obs_mxi4m5dk_cec2b2401c6c
tags: ["art sheet splitting", "scanline run detection", "image border localization", "profile peak localization", "printed name ground truth", "crop bound correction", "file_edit"]
timestamp: 2026-12-10T22:26:10.232916+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

Two patch operations to the art-sheet-splitting skill succeeded, replacing guidance with more reliable border and crop-bound rules. The changes emphasize exact scanline runs over summed profiles for edges and printed names as authoritative for filenames and item bounds. This matters because interior art strokes and off-by-one vision reads can otherwise cause incorrect cuts and nameless or sliced item names.

## Facts
- skill_manage returned success with operations_applied=2, and both patches for the art-sheet-splitting skill reported success.
- The first patch states that adjacent items produce pairs of lines: the right border of one plus the left border of the next, and the outer line of each pair bounds the item.
- The summed profile only locates the sheet; interior art strokes sum just as high and merge into the same groups, so a real border can be missing from it.
- Exact edges should be taken from one scanline through a row's middle using `runs(dark[y, :])` and the matching vertical scan; these return every edge at once, exactly.
- The second patch adds that printed names are ground truth for filenames, while a vision read of row/column counts can be off by one; scanline runs settle it.
- A whole row or column that loses its printed name means the crop bound is wrong, because the name sits inside every item's border; a nameless column or sliced name means an edge was taken too far in, so re-derive it from the scanline rather than the profile peak.
- Names also sit on one side of each item; that side must be inside the crop for the last column, where an interior art line is easiest to mistake for the border.

## Concepts
- art sheet splitting
- scanline run detection
- image border localization
- profile peak localization
- printed name ground truth
- crop bound correction

_Importance: 5 · Confidence: 1_
