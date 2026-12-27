---
type: discovery
title: Explored imgtagplus taxonomy system in tags.py
description: inspected tags.py axes, validators, thresholds, and metadata functions in imgtagplus-fork
resource: agentmemory://observation/obs_muqn94az_923ebb055a04
tags: ["tag taxonomy system", "UPPER_SNAKE_CASE normalization", "CNC laser tagging", "imgtagplus", "discovery"]
timestamp: 2026-10-02T07:30:57.417080+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The agent inspected imgtagplus/tags.py lines 186-418 and attempted to grep make_derived_tag, write_xmp, write_tag_sidecar, and app.py imports in the imgtagplus-fork repository. The visible output reveals a tag taxonomy with five axes, allowed value lists, normalization/validation helpers, a TaxonomyError exception, and constants for confidence thresholding and feedback hash prefixing. The command output was truncated before reaching the target functions and app.py header.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- imgtagplus/tags.py defines 5 taxonomy axes: process, geometry_kind, material_family, machine_context, output_intent
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE_CASE value tuples
- DERIVED_CONFIDENCE_THRESHOLD = 0.25 (minimum confidence to emit a derived process tag)
- FEEDBACK_HASH_PREFIX_LEN = 8 (leading hash chars used to bucket similar files)
- TaxonomyError(ValueError) is raised on invalid axis or value keys
- normalize_key() converts Title Case, kebab-case, snake_case, and lowercase to UPPER_SNAKE_CASE
- validate_axis_key() and validate_value_key() enforce the taxonomy contract
- Output was truncated; make_derived_tag, write_xmp, write_tag_sidecar, and app.py imports were not fully visible

## Concepts
- tag taxonomy system
- UPPER_SNAKE_CASE normalization
- CNC laser tagging
- imgtagplus

## Files
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
