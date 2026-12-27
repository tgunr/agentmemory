---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_mupvzas8_ab439e921370
tags: ["taxonomy configuration", "tag axes", "YAML configuration", "tag precedence rules", "fileread"]
timestamp: 2026-10-01T18:47:29.620293+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml file defining taxonomy/tag-editing configuration v0.1. It specifies axes, value lists, precedence, deletion, confirmation rules, and feedback fields for a tag system. The file is referenced by child tasks t_5dcb6595 and t_f8d7ce26 but is not loaded at runtime.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml; taxonomy_version: "0.1"; key_format: UPPER_SNAKE_CASE; label_format: Title Case
- Defined axes: process (required_for_classifier: true), geometry_kind, material_family (default_value: UNKNOWN), machine_context (nullable: true), output_intent (nullable: true)
- Value lists per axis include process values (PROFILE_CUT, POCKET_MILL, ENGRAVE, etc.), material_family (WOOD_SOFT, ACRYLIC, ALUMINUM, etc.), machine_context (LASER_CO2, CNC_ROUTER, etc.), output_intent (PRODUCTION, PROTOTYPE, etc.)
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions; confirmation rules require confirmed_by:[user, taxonomy_owner] and set_at_utc ISO8601 for user tags, confidence float 0-1 for derived tags
- Feedback fields consumed by similarity mechanism (task t_f8d7ce26); extension points include new_axis, promotion, and new_format (SVG/DXF gap in BASELINE.md)
- Referenced by child tasks t_5dcb6595 and t_f8d7ce26; not loaded by runtime

## Concepts
- taxonomy configuration
- tag axes
- YAML configuration
- tag precedence rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 4 · Confidence: 1_
