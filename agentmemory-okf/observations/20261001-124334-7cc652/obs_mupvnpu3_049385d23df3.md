---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy config
description: Reference config for child tasks t_5dcb6595 and t_f8d7ce26; not loaded by runtime
resource: agentmemory://observation/obs_mupvnpu3_049385d23df3
tags: ["taxonomy configuration", "tag editing", "DXF classification", "YAML config", "fileread"]
timestamp: 2026-10-01T18:38:29.253183+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

Read the taxonomy/tag-editing configuration reference used by child tasks. It defines the five classification axes with their allowed values, precedence, confirmation, and deletion rules, plus extension points for new axes and formats. It is documentation-only and not loaded at runtime.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
- Taxonomy version 0.1; keys UPPER_SNAKE_CASE, labels Title Case
- Axes: process (required for classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- Value lists defined for each axis (process: 9 values, geometry_kind: 8, material_family: 9, machine_context: 5, output_intent: 5)
- Precedence order: user_tags.confirmed_by=user, then user_overrides, then user_tags.confirmed_by=unvetted, then derived_tags
- Delete behavior persists in user_deletions; future scans suppress that axis value from derived_tags if classifier proposes it
- Extension points: new axis, promotion of unvetted to taxonomy_owner, new format (SVG/DXF) enabling derived_tags emission

## Concepts
- taxonomy configuration
- tag editing
- DXF classification
- YAML config

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 3 · Confidence: 1_
