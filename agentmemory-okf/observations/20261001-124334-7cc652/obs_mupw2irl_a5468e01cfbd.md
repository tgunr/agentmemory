---
type: CommandRun
title: Grep image loading and SVG/DXF gap references in imgtagplus-fork
description: Searched vlm.py, tagger.py, BASELINE.md, and CATEGORY_TAXONOMY.md for image loading and vector format gaps
resource: agentmemory://observation/obs_mupw2irl_a5468e01cfbd
tags: ["PIL Image.open image loading", "SVG/DXF vector format support gap", "derived_tags vs user_tags taxonomy", "confidence scoring on derived tags", "commandrun"]
timestamp: 2026-10-01T18:49:59.934485+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Ran grep across the imgtagplus-fork codebase to locate image loading entry points (_load_image, Image.open, tag_image, close) and SVG/DXF/vector/gap references in BASELINE.md and CATEGORY_TAXONOMY.md. Found both vlm.py and tagger.py load images via PIL Image.open converting to RGB, and confirmed the documented gap that .svg/.dxf are unsupported with no conversion path, plus the user_tags vs derived_tags taxonomy model.

## Facts
- Working clone at /Users/davec/Desktop/DXF/imgtagplus-fork; original untouched at /Users/davec/Desktop/DXF/imgtagplus
- imgtagplus/vlm.py: tag_image at line 256 calls _load_image at line 344 which uses Image.open(path).convert("RGB") at line 346
- imgtagplus/tagger.py: tag_image at line 240 calls _load_image at line 321 which uses Image.open(path).convert("RGB") at line 323
- BASELINE.md line 29: gap is "no SVG, no DXF" for classification task t_5054147f; line 74: IMAGE_EXTENSIONS lacks .svg/.dxf and there is no conversion path
- BASELINE.md lines 53-57 show fixture_plate.svg fixture with derived_tags including process, geometry_kind, material_family with confidence values
- CATEGORY_TAXONOMY.md lines 75, 79, 91: user_tags (confirmed_by: user, set_at_utc) override derived_tags; derived_tags have confidence float; taxonomy promotion moves user_tags to derived_tags with confirmed_by: taxonomy_owner

## Concepts
- PIL Image.open image loading
- SVG/DXF vector format support gap
- derived_tags vs user_tags taxonomy
- confidence scoring on derived tags

## Files
- `imgtagplus/vlm.py`
- `imgtagplus/tagger.py`
- `BASELINE.md`
- `CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
