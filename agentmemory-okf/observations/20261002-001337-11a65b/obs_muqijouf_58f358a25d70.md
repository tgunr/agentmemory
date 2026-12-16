---
type: FileRead
title: Read tags.py implementation
description: Inspecting taxonomy and normalization logic
resource: agentmemory://observation/obs_muqijouf_58f358a25d70
tags: ["UPPER_SNAKE_CASE", "data taxonomy", "input normalization", "validation logic", "fileread"]
timestamp: 2026-10-02T05:19:12.514449+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

The agent read a portion of tags.py to understand how tag keys are normalized and validated. This provides the rules for the system's data taxonomy and allowed value sets.

## Facts
- The file contains the core taxonomy definition including AXES: process, geometry_kind, material_family, machine_context, and output_intent.
- normalize_key() converts various input formats (Title Case, kebab-case, etc.) to UPPER_SNAKE_CASE using regex.
- VALUE_LIST_BY_AXIS defines the valid enumeration values for each supported axis.
- validate_axis_key() and validate_value_key() are used for enforcing the taxonomy contract.
- TaxonomyError is a custom exception for validation failures.

## Concepts
- UPPER_SNAKE_CASE
- data taxonomy
- input normalization
- validation logic

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
