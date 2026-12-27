---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy definition
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_muq18q22_b78cabecaf79
tags: ["taxonomy configuration", "tag editing axes", "YAML configuration", "tag precedence rules", "derived tags vs user tags", "similarity mechanism", "fileread"]
timestamp: 2026-10-01T21:14:47.395596+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file that defines tag-editing axes, value lists, precedence rules, confirmation requirements, and extension points. The file is version 0.1 and explicitly not loaded by runtime, serving as reference for child tasks t_5dcb6595 and t_f8d7ce26. It establishes the contract for user tags versus derived tags, deletion persistence, and future similarity-based scan feedback.

## Facts
- CATEGORY_CONFIG.yaml is a taxonomy/tag-editing configuration file, version 0.1, not loaded by runtime
- Referenced by child tasks t_5dcb6595 and t_f8d7ce26
- Defines 5 axes: process, geometry_kind, material_family, machine_context, output_intent; machine_context and output_intent are nullable, material_family defaults to UNKNOWN
- process axis values include PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists removed values in user_deletions list as axis_key or (axis_key, value_key) pairs
- User tag confirmation requires confirmed_by:[user, taxonomy_owner], set_at_utc ISO8601, no_confidence=true
- Derived tags require confidence float 0-1, no confirmed_by, scan_time_from_parent=true
- Feedback fields (similar_file_hash_pattern, user_confirmed_axes, user_deleted_axes, user_overrides, applied_at_utc) are consumed by similarity mechanism t_f8d7ce26 but not implemented here
- Extension points allow new axis addition, taxonomy_owner promotion, and SVG/DXF format support for derived_tags emission

## Concepts
- taxonomy configuration
- tag editing axes
- YAML configuration
- tag precedence rules
- derived tags vs user tags
- similarity mechanism

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
