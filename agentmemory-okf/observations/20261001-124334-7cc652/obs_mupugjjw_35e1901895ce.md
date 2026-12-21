---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: CNC & Laser design asset classification taxonomy on feature/classification branch
resource: agentmemory://observation/obs_mupugjjw_35e1901895ce
tags: ["Category taxonomy", "CNC laser design assets", "Orthogonal axes classification", "JSON sidecar data contract", "User tags and deletions", "Taxonomía de categorías", "fileread"]
timestamp: 2026-10-01T18:04:54.902365+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the category taxonomy markdown file defining a 5-axis orthogonal classification system for CNC/laser design files. The document specifies stable UPPER_SNAKE_CASE keys, title-case labels, normalization rules, missing/ambiguous handling, and a JSON sidecar data contract consumed by child tasks for editable tags and similar-file feedback.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
- Status: design artifact, no classifier pipeline yet, consumers are child tasks t_5dcb6595 and t_f8d7ce26
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- geometry_kind values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- material_family values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- machine_context values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- output_intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Normalization: keys are UPPER_SNAKE_CASE and stable, labels are title-case and may change
- Empty classification is {} not UNCATEGORIZED; UI treats empty as needs user input
- Score threshold default 0.25 in app.py; below threshold suppresses all derived axes
- Data contract: per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans

## Concepts
- Category taxonomy
- CNC laser design assets
- Orthogonal axes classification
- JSON sidecar data contract
- User tags and deletions
- Taxonomía de categorías

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
