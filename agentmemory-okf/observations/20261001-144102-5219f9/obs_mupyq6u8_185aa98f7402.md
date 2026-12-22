---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: Tag-editing config v0.1 with axes, value lists, precedence, and confirmation rules
resource: agentmemory://observation/obs_mupyq6u8_185aa98f7402
tags: ["taxonomy configuration", "tag editing", "YAML configuration", "axes and value lists", "precedence rules", "fileread"]
timestamp: 2026-10-01T20:04:23.449741+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 3
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file, which defines tag-editing axes, value lists, precedence, confirmation rules, and feedback fields for a CNC/laser tagging system. The file is version 0.1, explicitly marked as not loaded by runtime, and serves as reference documentation for child tasks t_5dcb6595 and t_f8d7ce26.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml (89 lines, 2444 bytes)
- taxonomy_version: "0.1"; key_format: UPPER_SNAKE_CASE; label_format: Title Case
- 5 axes defined: process (required_for_classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- Precedence order: user_tags.confirmed_by=user → user_overrides → user_tags.confirmed_by=unvetted → derived_tags
- Confirm rules: user tags require confirmed_by [user, taxonomy_owner], set_at_utc ISO8601, no_confidence; derived tags require confidence float 0-1, no confirmed_by, scan_time_from_parent
- Extension points: new_axis, promotion (unvetted→taxonomy_owner), new_format (SVG/DXF enables derived_tags)
- Not loaded by runtime; reference for child tasks t_5dcb6595 and t_f8d7ce26

## Concepts
- taxonomy configuration
- tag editing
- YAML configuration
- axes and value lists
- precedence rules

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 3 · Confidence: 1_
