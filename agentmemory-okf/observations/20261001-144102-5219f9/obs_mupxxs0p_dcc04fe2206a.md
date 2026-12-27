---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_mupxxs0p_dcc04fe2206a
tags: ["taxonomy configuration", "tag editing axes and values", "precedence rules", "confirmation rules", "derived tags", "fileread"]
timestamp: 2026-10-01T19:42:17.877047+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml file which defines a tag-editing taxonomy with axes, value lists, precedence rules, deletion behavior, confirmation rules, and extension points. The file is configuration reference only and not loaded at runtime, serving as a specification for child tasks related to tag classification and similarity mechanisms.

## Facts
- File is taxonomy/tag-editing configuration v0.1, not loaded by runtime
- Defines 6 axes: process, geometry_kind, material_family, machine_context, output_intent
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions and suppresses axis values from derived_tags on future scans
- Confirmation rules require confirmed_by=[user, taxonomy_owner] for user tags and confidence float 0-1 for derived tags
- Extension points allow new axes, promotion by taxonomy_owner, and new formats (SVG/DXF) without changing taxonomy
- Referenced by child tasks t_5dcb6595 and t_f8d7ce26

## Concepts
- taxonomy configuration
- tag editing axes and values
- precedence rules
- confirmation rules
- derived tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
