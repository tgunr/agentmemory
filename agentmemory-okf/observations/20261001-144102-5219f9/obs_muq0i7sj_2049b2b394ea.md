---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy definition
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_muq0i7sj_2049b2b394ea
tags: ["taxonomy configuration", "axis-based tagging", "YAML configuration", "DXF imgtagplus fork", "fileread"]
timestamp: 2026-10-01T20:54:10.667132+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file, which defines an axis-based tagging schema for manufacturing processes, geometry kinds, material families, machine contexts, and output intents. The file is marked as not loaded by runtime but serves as a reference for two child tasks related to similarity mechanism and tag editing. It includes precedence rules, confirmation rules, deletion behavior, and extension points for future taxonomy evolution.

## Facts
- File defines taxonomy version 0.1 with key_format UPPER_SNAKE_CASE and label_format Title Case
- Five axes defined: process (required_for_classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- Value lists: process has 10 values, geometry_kind has 8, material_family has 10, machine_context has 5, output_intent has 5
- Not loaded by runtime; serves as reference for child tasks t_5dcb6595 and t_f8d7ce26
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Confirmations require confirmed_by [user, taxonomy_owner], set_at_utc ISO8601, no_confidence true
- Derived tags require confidence float_range_0_1, no_confirmed_by true, scan_time_from_parent true
- Extension points allow new_axis, promotion by taxonomy_owner, and new_format SVG/DXF support

## Concepts
- taxonomy configuration
- axis-based tagging
- YAML configuration
- DXF imgtagplus fork

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
