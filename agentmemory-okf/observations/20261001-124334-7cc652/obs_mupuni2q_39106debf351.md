---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_mupuni2q_39106debf351
tags: ["taxonomy configuration", "axis-based tag classification", "tag precedence rules", "YAML config", "CNC/DXF tagging", "fileread"]
timestamp: 2026-10-01T18:10:19.581838+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file (89 lines, 2444 bytes). This file defines the axis-based tag taxonomy for CNC/DXF tag editing, including axes, value lists, precedence rules, deletion behavior, confirmation rules, and extension points. It is a reference configuration not loaded by runtime, used by child tasks t_5dcb6595 and t_f8d7ce26.

## Facts
- File defines taxonomy/tag-editing configuration v0.1; not loaded by runtime; reference for child tasks t_5dcb6595 and t_f8d7ce26
- Key format UPPER_SNAKE_CASE, label format Title Case
- Five axes defined: process (required_for_classifier=true), geometry_kind, material_family (default_value=UNKNOWN), machine_context (nullable), output_intent (nullable)
- Value lists enumerated per axis (e.g., process: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL)
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions and suppresses axis values from future derived_tags
- Confirmation rules require confirmed_by=[user, taxonomy_owner], set_at_utc ISO8601 for user tags; derived tags require confidence float 0-1
- Feedback fields for similarity mechanism include similar_file_hash_pattern, user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc
- Extension points: new_axis, promotion (unvetted->taxonomy_owner), new_format (SVG/DXF enables derived_tags emission)

## Concepts
- taxonomy configuration
- axis-based tag classification
- tag precedence rules
- YAML config
- CNC/DXF tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
