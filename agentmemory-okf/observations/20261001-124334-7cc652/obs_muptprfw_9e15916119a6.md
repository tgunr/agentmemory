---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_muptprfw_9e15916119a6
tags: ["Category Taxonomy", "CNC laser design assets", "orthogonal axes classification", "JSON sidecar data contract", "fileread"]
timestamp: 2026-10-01T17:44:05.416186+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_TAXONOMY.md design artifact describing a 5-axis orthogonal taxonomy for CNC/laser design files. The document defines stable UPPER_SNAKE_CASE keys, normalization rules, missing/ambiguous handling, and a JSON sidecar data contract consumed by child tasks t_5dcb6595 and t_f8d7ce26. Content was truncated after line 70.

## Facts
- Document defines Category Taxonomy for CNC & Laser Design Assets on branch feature/classification
- Status: design artifact, no classifier pipeline yet
- Consumer tasks: t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Taxonomy v0.1 uses UPPER_SNAKE_CASE stable keys with title-case labels
- Process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Geometry values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- Material values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- Machine values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- Output intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Default confidence threshold is 0.25 in app.py; below it yields empty {} classification
- Empty classification is {} not UNCATEGORIZED; UI treats empty as needs user input
- Data contract: per-file JSON sidecar alongside .xmp or .imgtagplus.json with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Content truncated at line 70

## Concepts
- Category Taxonomy
- CNC laser design assets
- orthogonal axes classification
- JSON sidecar data contract

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
