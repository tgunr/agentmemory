---
type: FileRead
title: Read tail of tags.py showing tag merge, axis values, and taxonomy summary
description: imgtagplus-fork Python tag taxonomy module, lines 569-623
resource: agentmemory://observation/obs_muq3wwt2_027b68a4839e
tags: ["Python tag taxonomy", "user overrides", "merge_tags", "taxonomy_summary", "axis values validation", "precedence hierarchy", "fileread"]
timestamp: 2026-10-01T22:29:35.122548+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read the final section of tags.py, revealing how user overrides are validated and merged into tags, how axis value lists are exposed, and how the full taxonomy is serialized for the UI with a defined precedence hierarchy.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Read offset 569, limit 55; total file is 623 lines, 27168 bytes, not truncated
- user_overrides dict is built from override_axes mapping, validating axis keys and value keys via validate_axis_key / validate_value_key, skipping TaxonomyError entries
- merge_tags is called with derived_tags, user_tags, user_overrides, and user_deletions (list of deleted_axes)
- iter_axis_values(axis) returns allowed value keys for an axis after validation via VALUE_LIST_BY_AXIS
- taxonomy_summary() returns JSON-friendly structure with axes (key, label, values), precedence order ["user_confirmed", "user_override", "user_unvetted", "derived"], and derived_confidence_threshold

## Concepts
- Python tag taxonomy
- user overrides
- merge_tags
- taxonomy_summary
- axis values validation
- precedence hierarchy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
