---
type: FileRead
title: CATEGORY_TAXONOMY.md read — CNC/laser design taxonomy
description: Read /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_mupyhg5i_2ce334cd18ad
tags: ["taxonomy design", "CNC laser design assets", "orthogonal axes classification", "JSON sidecar metadata", "user tag overrides", "fileread"]
timestamp: 2026-10-01T19:57:35.618774+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 4
confidence: 1
---
# Summary

The agent read CATEGORY_TAXONOMY.md, which defines a 5-axis orthogonal taxonomy for CNC/laser design files. The document specifies allowed UPPER_SNAKE_CASE values per axis, normalization rules for ambiguous/missing classifications, a 0.25 confidence threshold for suppression, and a JSON sidecar data contract for derived tags, user overrides, deletions, and feedback patterns. This is a design artifact consumed by child tasks for tag persistence and similar-file feedback.

## Facts
- Taxonomy defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Geometry kind values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- Material family values include UNKNOWN; machine_context includes LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- Default classification threshold is 0.25 in app.py; empty classification is {} not UNCATEGORIZED
- JSON sidecar contract includes derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Status: design artifact (no classifier pipeline yet) on branch feature/classification
- Consumers: child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)

## Concepts
- taxonomy design
- CNC laser design assets
- orthogonal axes classification
- JSON sidecar metadata
- user tag overrides

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 4 · Confidence: 1_
