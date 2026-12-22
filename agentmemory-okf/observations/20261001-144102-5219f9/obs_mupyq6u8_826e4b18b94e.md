---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design spec
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_mupyq6u8_826e4b18b94e
tags: ["CNC/laser design taxonomy", "orthogonal classification axes", "JSON sidecar metadata contract", "user override and deletion persistence", "分类学 (taxonomy)", "fileread"]
timestamp: 2026-10-01T20:04:23.450064+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 6
confidence: 1
---
# Summary

Read the category taxonomy design document defining a 5-axis orthogonal classification system for CNC/laser design files. It specifies stable UPPER_SNAKE_CASE keys, normalization rules (user overrides, deletions, confidence thresholds), and the JSON sidecar data contract consumed by upcoming child tasks for tag editing and similarity feedback. No classifier implementation exists yet.

## Facts
- Taxonomy v0.1 for CNC & laser design assets with 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent; tags are (axis, value) pairs in UPPER_SNAKE_CASE
- Process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL; geometry_kind: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- material_family includes UNKNOWN (never inferred from filename); machine_context: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS; output_intent: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Empty classification is {} (not UNCATEGORIZED); score below threshold 0.25 (app.py) suppresses all derived axes; ambiguous/missing format yields {} tags
- Data contract: per-file JSON sidecar with derived_tags, user_tags (user_confirmed), user_deletions, user_overrides, feedback_for_future_scans; consumed by child tasks t_5dcb6595 and t_f8d7ce26
- Status: design artifact only, no classifier pipeline yet; lives on feature/classification branch

## Concepts
- CNC/laser design taxonomy
- orthogonal classification axes
- JSON sidecar metadata contract
- user override and deletion persistence
- 分类学 (taxonomy)

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 6 · Confidence: 1_
