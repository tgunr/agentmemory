---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: CNC/laser classification taxonomy v0.1 and sidecar data contract
resource: agentmemory://observation/obs_mupzbjlb_d60058e47f33
tags: ["CNC laser taxonomy", "classification axes", "UPPER_SNAKE_CASE keys", "data contract", "editable tags", "similar-file feedback", "fileread"]
timestamp: 2026-10-01T20:20:59.755336+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

The taxonomy defines five orthogonal axes and stable keys for CNC/laser design assets, including normalization and handling rules for ambiguous, low-confidence, missing, and empty classifications. It also specifies the per-file JSON sidecar contract consumed by editable-tag persistence and similar-file feedback tasks.

## Facts
- File is a design artifact on feature/classification; no classifier pipeline exists yet.
- Consumers are child tasks t_5dcb6595 (editable tags and persistence) and t_f8d7ce26 (similar-file feedback influence).
- Classification uses five orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent.
- process keys: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL.
- geometry_kind keys: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR.
- material_family keys: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN.
- machine_context keys: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS.
- output_intent keys: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL.
- Normalization uses stable UPPER_SNAKE_CASE keys and title-case labels; axis is separated from value.
- Ambiguous files may emit two process tags; user confirmation selects primary, and deleted axes are persisted.
- Unrecognized formats produce no category tags ({}); taxonomy is applied only after format detection.
- Derived process is suppressed below the default threshold of 0.25, along with other axes.
- Empty classification is {} rather than a synthetic UNCATEGORIZED value.
- Unvetted user-added tags remain in user_tags with user_added=unvetted.
- Unspecified material is represented as UNKNOWN, not inferred from filename.
- Per-file sidecar contract includes file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans.

## Concepts
- CNC laser taxonomy
- classification axes
- UPPER_SNAKE_CASE keys
- data contract
- editable tags
- similar-file feedback

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 3 · Confidence: 1_
