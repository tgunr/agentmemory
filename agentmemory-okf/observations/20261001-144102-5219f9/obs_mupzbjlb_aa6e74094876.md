---
type: FileRead
title: CATEGORY_CONFIG.yaml taxonomy/tag-editing config
description: Reference config for child tasks t_5dcb6595, t_f8d7ce26; not loaded by runtime
resource: agentmemory://observation/obs_mupzbjlb_aa6e74094876
tags: ["taxonomy config", "tag precedence", "derived tags", "user deletions", "confirmation rules", "fileread"]
timestamp: 2026-10-01T20:20:59.754663+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy/tag-editing reference config. It defines five axes with controlled value lists, precedence rules for merging user vs derived tags, deletion persistence, confirmation requirements, and extension points. It is documentation only and not loaded by runtime, intended for child tasks t_5dcb6595 and t_f8d7ce26.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml (89 lines)
- taxonomy_version: "0.1"; key_format: UPPER_SNAKE_CASE; label_format: Title Case
- Five axes: process (required for classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- process values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- geometry_kind values: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- material_family values: WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, UNKNOWN
- machine_context values: LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, UV_FLATS
- output_intent values: PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, FUNCTIONAL
- Precedence per_axis_order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- delete_behavior persists in user_deletions as axis_key or (axis_key, value_key) pairs; future scans suppress that axis value from derived_tags
- confirmation_rules: user tags require confirmed_by in [user, taxonomy_owner], set_at_utc ISO8601, no_confidence; derived tags require confidence float 0-1, no_confirmed_by, scan_time_from_parent
- feedback_for_future_scans consumed by similarity mechanism (t_f8d7ce26, not implemented): similar_file_hash_pattern, user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc
- Extension points: new_axis (add to axes + value_list_by_axis, JSON contract unchanged), promotion (unvetted->taxonomy_owner + add value), new_format SVG/DXF enables derived_tags emission but doesn't change taxonomy

## Concepts
- taxonomy config
- tag precedence
- derived tags
- user deletions
- confirmation rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
