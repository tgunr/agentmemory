---
type: FileRead
title: Read taxonomy constants and tag validation functions
description: imgtagplus/tags.py lines 183-274 defining axes, allowed values, and key normalization
resource: agentmemory://observation/obs_muq1g5mr_baf32ed86d2a
tags: ["tag taxonomy", "UPPER_SNAKE_CASE normalization", "axis validation", "TaxonomyError", "fileread"]
timestamp: 2026-10-01T21:20:34.176942+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the middle section of imgtagplus/tags.py, which establishes the tag taxonomy infrastructure: canonical axes, allowed value lists per axis, key normalization to UPPER_SNAKE_CASE, provenance constants, and validation helpers including TaxonomyError. This is core configuration for how user tags are categorized and validated in the imgtagplus fork.

## Facts
- Module defines _AXES tuple with canonical axes: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key() converts Title Case, kebab-case, snake_case, or lowercase input to UPPER_SNAKE_CASE, returning empty string for non-string/empty input
- AXES is a public re-export of _AXES; _AXIS_LOOKUP maps normalized keys to canonical lowercase names
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE value tuples (e.g., process: PROFILE_CUT, POCKET_MILL, ENGRAVE, etc.)
- USER_CONFIRMED_BY provenance values are user, taxonom owner, unvetted; DERIVED_CONFIDENCE_THRESHOLD is 0.25; FEEDBACK_HASH_PREFIX_LEN is 8
- TaxonomyError extends ValueError for tag/axis/payload contract violations
- label_for() converts canonical keys to human labels (POCKET_MILL → Pocket Mill); validate_axis_key() returns canonical axis name or raises TaxonomyError

## Concepts
- tag taxonomy
- UPPER_SNAKE_CASE normalization
- axis validation
- TaxonomyError

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
