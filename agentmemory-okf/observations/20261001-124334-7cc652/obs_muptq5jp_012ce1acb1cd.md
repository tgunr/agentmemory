---
type: FileRead
title: Read CATEGORY_CONFIG.yaml taxonomy configuration
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
resource: agentmemory://observation/obs_muptq5jp_012ce1acb1cd
tags: ["taxonomy configuration", "tag editing", "axis-based classification", "precedence rules", "derived tags vs user tags", "YAML config", "fileread"]
timestamp: 2026-10-01T17:44:23.698038+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file that defines axes, value lists, precedence rules, deletion behavior, and confirmation rules for tag editing. It is reference documentation for child tasks t_5dcb6595 and t_f8d7ce26 and is not loaded at runtime, but it establishes the taxonomy structure the classifier and similarity mechanism will operate against.

## Facts
- File defines taxonomy/tag-editing configuration v0.1 with key_format UPPER_SNAKE_CASE and label_format Title Case
- Five axes defined: process, geometry_kind, material_family, machine_context, output_intent; process is required_for_classifier, material_family defaults to UNKNOWN, machine_context and output_intent are nullable
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions and suppresses axis values from derived_tags on future scans
- Confirmation rules: user tags require confirmed_by [user, taxonomy_owner], set_at_utc ISO8601, no_confidence; derived tags require confidence float_range_0_1, no_confirmed_by, scan_time_from_parent
- Extension points: new axis, promotion (unvetted -> taxonomy_owner), new format (SVG/DXF enables derived_tags without changing taxonomy)
- File is reference only, not loaded by runtime; consumed by similarity mechanism task t_f8d7ce26 (not implemented)
- 89 lines, 2444 bytes, not truncated

## Concepts
- taxonomy configuration
- tag editing
- axis-based classification
- precedence rules
- derived tags vs user tags
- YAML config

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 5 · Confidence: 1_
