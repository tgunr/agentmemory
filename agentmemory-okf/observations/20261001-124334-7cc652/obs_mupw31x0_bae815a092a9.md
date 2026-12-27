---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_mupw31x0_bae815a092a9
tags: ["category taxonomy", "orthogonal axes classification", "CNC laser design assets", "JSON sidecar data contract", "classification pipeline", "fileread"]
timestamp: 2026-10-01T18:50:24.751995+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 6
confidence: 1
---
# Summary

Read the category taxonomy markdown defining a 5-axis orthogonal classification system for CNC/laser design files. The document establishes stable UPPER_SNAKE_CASE keys, normalization rules, ambiguity handling, and a JSON sidecar data contract consumed by two child tasks. This is a pre-implementation design artifact guiding tag persistence and feedback logic.

## Facts
- File is a design artifact on branch feature/classification; no classifier pipeline exists yet
- Consumers are child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent; tags are (axis, value) pairs
- Process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Geometry values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- Material values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- Machine context values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- Output intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Normalization rule: score below 0.25 threshold (in app.py) yields no derived tags; empty classification is {} not UNCATEGORIZED
- Data contract: per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Conflicting scores emit both tags; user edit selects primary and deletes the other

## Concepts
- category taxonomy
- orthogonal axes classification
- CNC laser design assets
- JSON sidecar data contract
- classification pipeline

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 6 · Confidence: 1_
