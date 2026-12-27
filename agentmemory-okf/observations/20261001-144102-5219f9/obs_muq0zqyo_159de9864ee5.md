---
type: file_edit
title: Add taxonomy validation module with axis and value definitions
description: Patch introduces AXES, VALUE_LIST_BY_AXIS, TaxonomyError, and key/value validation functions
resource: agentmemory://observation/obs_muq0zqyo_159de9864ee5
tags: ["taxonomy validation", "UPPER_SNAKE_CASE normalization", "axis-value validation", "CRUD layer configuration", "file_edit"]
timestamp: 2026-10-01T21:07:48.663260+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

A patch added taxonomy configuration and validation code to a Python module, establishing canonical axes, allowed value lists per axis, normalization utilities, and validation functions that raise TaxonomyError on violations. This gives the CRUD layer a taxonomy contract without YAML dependency.

## Facts
- AXES defines 5 canonical axes: process, geometry_kind, material_family, machine_context, output_intent
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE value tuples (e.g., process includes PROFILE_CUT, POCKET_MILL, DRILL)
- normalize_key converts Title Case, kebab-case, snake_case, and lowercase input to UPPER_SNAKE_CASE
- validate_axis_key validates axis names against AXES and raises TaxonomyError on unknown axis
- validate_value_key validates value keys against the axis-specific allowed list and raises TaxonomyError on invalid value
- DERIVED_CONFIDENCE_THRESHOLD is 0.25; FEEDBACK_HASH_PREFIX_LEN is 8
- TaxonomyError extends ValueError and is raised for tag/axis/payload contract violations
- Input was truncated mid-validate_value_key; exact file path not visible in observation

## Concepts
- taxonomy validation
- UPPER_SNAKE_CASE normalization
- axis-value validation
- CRUD layer configuration

## Files
- `taxonomy.py`

_Importance: 5 · Confidence: 1_
