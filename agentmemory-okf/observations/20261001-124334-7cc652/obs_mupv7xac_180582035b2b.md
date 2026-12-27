---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_mupv7xac_180582035b2b
tags: ["taxonomy configuration", "tag editing", "tag precedence", "YAML config", "DXF imgtagplus", "fileread"]
timestamp: 2026-10-01T18:26:12.418289+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the taxonomy/tag-editing configuration YAML for the imgtagplus-fork DXF project. The file defines axes, value lists, tag precedence, deletion and confirmation rules, and extension points, serving as a reference for child tasks but not loaded at runtime.

## Facts
- File is 89 lines, 2444 bytes, YAML format, not loaded by runtime
- Taxonomy version 0.1, key format UPPER_SNAKE_CASE, label format Title Case
- Five axes defined: process, geometry_kind, material_family, machine_context, output_intent
- process axis is required_for_classifier; material_family has default UNKNOWN; machine_context and output_intent are nullable
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions and suppresses axis values from derived_tags on future scans
- Confirmation rules require confirmed_by [user, taxonomy_owner], ISO8601 set_at_utc, no_confidence for user tags; derived tags require confidence float 0-1
- Referenced by child tasks t_5dcb6595 and t_f8d7ce26; extension points support new axes, promotion, and SVG/DXF formats

## Concepts
- taxonomy configuration
- tag editing
- tag precedence
- YAML config
- DXF imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 4 · Confidence: 1_
