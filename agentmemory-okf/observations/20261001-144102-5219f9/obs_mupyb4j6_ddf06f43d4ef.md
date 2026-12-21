---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy/tag-editing config v0.1
description: Reference config for child tasks t_5dcb6595 and t_f8d7ce26; not runtime-loaded
resource: agentmemory://observation/obs_mupyb4j6_ddf06f43d4ef
tags: ["taxonomy configuration", "tag editing precedence", "classifier derived tags", "user deletions and overrides", "SVG DXF format support", "fileread"]
timestamp: 2026-10-01T19:52:40.620109+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

A read of CATEGORY_CONFIG.yaml returned a v0.1 taxonomy/tag-editing configuration intended as reference for child tasks rather than runtime-loaded behavior. It defines axes and allowed values, tag precedence, deletion persistence, confirmation rules, and feedback fields for future scans. This matters because it specifies how tags and derived classifier values should be resolved and how the taxonomy may be extended.

## Facts
- File is CATEGORY_CONFIG.yaml, a taxonomy/tag-editing configuration version 0.1; comments state it is a reference for child tasks t_5dcb6595 and t_f8d7ce26 and is not loaded by runtime.
- taxonomy_version is 0.1; key_format is UPPER_SNAKE_CASE; label_format is Title Case.
- Axes are process with required_for_classifier true; geometry_kind with no extra constraints; material_family with default_value UNKNOWN; machine_context with nullable true; output_intent with nullable true.
- process values are PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, and STENCIL.
- geometry_kind values are CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, and FITTING_PAIR.
- material_family values are WOOD_SOFT, WOOD_HARD, ACRYLIC, POLYCARB, ALUMINUM, STEEL, COMPOSITE_PANEL, PAPER_CARD, and UNKNOWN.
- machine_context values are LASER_CO2, LASER_FIBER, CNC_ROUTER, PEN_PLOTTER, and UV_FLATS.
- output_intent values are PRODUCTION, PROTOTYPE, TEMPLATE, DECORATIVE, and FUNCTIONAL.
- Precedence is user_tags.confirmed_by=user, then user_overrides, then user_tags.confirmed_by=unvetted, then derived_tags.
- delete_behavior persists in user_deletions; list_format is a list of axis_key or axis_key/value_key pairs; future_scan_effect suppresses that axis value from derived_tags if the classifier proposes it.
- user_tag_requires confirmed_by [user, taxonomy_owner], set_at_utc as ISO8601, and no_confidence true; derived_tag_requires confidence as float_range_0_1, no_confirmed_by true, and scan_time_from_parent true.
- feedback_for_future_scans fields are similar_file_hash_pattern as hash-prefix-bucket or perceptual-hash group, user_confirmed_axes as a list of axis keys user locked, user_deleted_axes as a list of axis keys user removed, user_overrides as a mapping from axis_key to user_value_key, and applied_at_utc as ISO8601 of edit save; this feedback is consumed by similarity mechanism t_f8d7ce26 and is not implemented here.
- extension_points are: new_axis by adding to axes and value_list_by_axis with JSON contract unchanged because axes are object keys; promotion by taxonomy_owner changing user_tags.confirmed_by from unvetted to taxonomy_owner and adding a value to value_list_by_axis; new_format SVG/DXF support identified as a BASELINE.md gap that enables derived_tags emission but does not change taxonomy.

## Concepts
- taxonomy configuration
- tag editing precedence
- classifier derived tags
- user deletions and overrides
- SVG DXF format support

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 3 · Confidence: 1_
