---
type: CommandRun
title: Discovered function and class definitions in tags.py
description: grep output lists line numbers for all top-level defs/classes in imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2mn2j_c0153412f4b4
tags: ["Python module API discovery", "grep code navigation", "commandrun"]
timestamp: 2026-10-01T21:53:36.328087+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

A terminal grep command was executed to enumerate all top-level function and class definitions in imgtagplus/tags.py, producing a line-numbered index of the module's public API surface including taxonomy validation, tag construction, feedback artifact building, and axis iteration utilities.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork
- grep pattern matched ^def , ^class , ^_AXES , ^_AXIS in imgtagplus/tags.py
- _AXES tuple defined at line 186
- normalize_key at line 195, _AXIS_LOOKUP at line 217
- TaxonomyError class at line 256; label_for at 260, validate_axis_key at 268, validate_value_key at 279, validate_confidence at 294
- _utc_now_iso at 307, make_derived_tag at 311, make_user_tag at 326, make_override at 354
- merge_tags at 379, hash_prefix_pattern at 474, build_feedback_artifact at 487
- apply_feedback_at_scan at 543, iter_axis_values at 596, taxonomy_summary at 601
- Exit code 0, no error

## Concepts
- Python module API discovery
- grep code navigation

## Files
- `imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
