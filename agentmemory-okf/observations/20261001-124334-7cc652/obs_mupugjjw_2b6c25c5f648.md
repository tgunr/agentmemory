---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_mupugjjw_2b6c25c5f648
tags: ["taxonomy configuration", "tag editing", "YAML config", "CNC/DXF tagging", "confirmation rules", "fileread"]
timestamp: 2026-10-01T18:04:54.902289+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file defining tag-editing axes, value lists, precedence, and confirmation rules for a CNC/DXF tagging system. The file is version 0.1, not loaded by runtime, and serves as reference for child tasks t_5dcb6595 and t_f8d7ce26. It establishes rules for user-confirmed and derived tags plus extension points for new axes and formats.

## Facts
- File is taxonomy/tag-editing configuration version 0.1, not loaded by runtime
- Defines 5 axes: process (required_for_classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- Each axis has an enumerated value list; key format is UPPER_SNAKE_CASE, label format is Title Case
- Defines tag precedence order, delete behavior (persist in user_deletions), and confirmation rules for user tags vs derived tags
- References child tasks t_5dcb6595 and t_f8d7ce26; feedback fields consumed by similarity mechanism not implemented here
- Extension points allow new axes, promotion of user_tags.confirmed_by, and new SVG/DXF formats

## Concepts
- taxonomy configuration
- tag editing
- YAML config
- CNC/DXF tagging
- confirmation rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 2 · Confidence: 1_
