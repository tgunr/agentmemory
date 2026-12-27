---
type: FileRead
title: Read tags.py taxonomy constants and validators (lines 186-419)
description: imgtagplus/tags.py in imgtagplus-fork repo
resource: agentmemory://observation/obs_muqn174b_e693f90c10fc
tags: ["taxonomy validation", "UPPER_SNAKE_CASE normalization", "axis/value contract", "fileread"]
timestamp: 2026-10-02T07:24:47.816627+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read a section of imgtagplus/tags.py exposing the core taxonomy contract: five axes, normalized key handling, allowed value lists, provenance/confidence constants, and validation helpers. Output truncated before completing validate_value_key, so full behavior of that function is not captured.

## Facts
- Defines _AXES/AXES tuple: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key converts Title/kebab/snake/lowercase input to UPPER_SNAKE_CASE; returns "" for empty/non-string
- _AXIS_LOOKUP maps normalized axis to canonical lowercase name
- VALUE_LIST_BY_AXIS lists allowed UPPER_SNAKE keys for each of the 5 axes
- USER_CONFIRMED_BY = ("user", "taxonomy_owner", "unvetted"); DERIVED_CONFIDENCE_THRESHOLD = 0.25; FEEDBACK_HASH_PREFIX_LEN = 8
- TaxonomyError(ValueError) raised on contract violations
- label_for converts canonical key to Title Case human label
- validate_axis_key returns canonical axis or raises TaxonomyError
- validate_value_key normalizes value and checks against allowed list for axis
- Output was truncated mid-function; remainder not shown

## Concepts
- taxonomy validation
- UPPER_SNAKE_CASE normalization
- axis/value contract

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
