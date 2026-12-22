---
type: FileRead
title: Taxonomy constants and validation functions in tags.py
description: Read lines 186-300 and 605-682 of imgtagplus/tags.py
resource: agentmemory://observation/obs_muqmqsbn_35ac4c29798a
tags: ["tag taxonomy", "UPPER_SNAKE_CASE normalization", "TaxonomyError validation", "fileread"]
timestamp: 2026-10-02T07:16:42.080832+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the taxonomy module of imgtagplus/tags.py, revealing axis definitions, value lists, key normalization, and validation helpers. This establishes the tag taxonomy contract used by the project for classifying manufacturing tags.

## Facts
- Defines _AXES tuple with process, geometry_kind, material_family, machine_context, output_intent
- normalize_key converts Title Case, kebab-case, snake_case, or lowercase to UPPER_SNAKE_CASE
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE value keys
- TaxonomyError is a ValueError subclass raised on tag/axis/payload contract violations
- validate_axis_key and validate_value_key return canonical names or raise TaxonomyError
- DERIVED_CONFIDENCE_THRESHOLD is 0.25; FEEDBACK_HASH_PREFIX_LEN is 8

## Concepts
- tag taxonomy
- UPPER_SNAKE_CASE normalization
- TaxonomyError validation

## Files
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
