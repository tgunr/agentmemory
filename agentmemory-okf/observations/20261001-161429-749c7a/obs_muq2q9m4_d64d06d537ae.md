---
type: CommandRun
title: Inspected module-level tag taxonomy constants in imgtagplus/tags.py
description: grep and sed output for AXES, VALUE_LIST_BY_AXIS, USER_CONFIRMED_BY, DERIVED_CONFIDENCE_THRESHOLD, FEEDBACK_HASH_PREFIX_LEN
resource: agentmemory://observation/obs_muq2q9m4_d64d06d537ae
tags: ["tag taxonomy constants", "axis validation", "VALUE_LIST_BY_AXIS", "DERIVED_CONFIDENCE_THRESHOLD", "commandrun"]
timestamp: 2026-10-01T21:56:25.511937+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

The engineer searched imgtagplus/tags.py for tag-taxonomy constants and printed lines 186-255 to confirm the axis definitions, allowed value lists, provenance values, confidence threshold, and feedback hash prefix length. These constants drive validation in validate_axis_key and derived-tag emission logic elsewhere in the module. The output confirms the current taxonomy surface used by callers consuming AXES and VALUE_LIST_BY_AXIS.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- AXES defines six canonical axes: process, geometry_kind, material_family, machine_context, output_intent
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE_CASE keys, e.g. process includes PROFILE_CUT, POCKET_MILL, DRILL; material_family includes WOOD, ACRYLIC, STEEL, UNKNOWN
- USER_CONFIRMED_BY tuple is ("user", "taxonomy_owner", "unvetted")
- DERIVED_CONFIDENCE_THRESHOLD float = 0.25
- FEEDBACK_HASH_PREFIX_LEN int = 8
- normalize_key(raw) converts Title Case, kebab-case, snake_case, lowercase to UPPER_SNAKE_CASE; returns "" for None/empty
- _AXIS_LOOKUP maps normalized keys to canonical axis names for case-insensitive lookup

## Concepts
- tag taxonomy constants
- axis validation
- VALUE_LIST_BY_AXIS
- DERIVED_CONFIDENCE_THRESHOLD

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
