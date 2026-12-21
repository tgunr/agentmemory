---
type: CommandRun
title: Inspected tag normalization and axis validation in tags.py
description: grep output for normalize_key, _AXIS_LOOKUP, validate_axis_key, and _AXES
resource: agentmemory://observation/obs_muqhrgyk_77a43af6b882
tags: ["tag key normalization", "axis validation", "taxonomy lookup", "UPPER_SNAKE_CASE", "commandrun"]
timestamp: 2026-10-02T04:57:15.929915+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

Ran grep to inspect the taxonomy layer in tags.py, confirming how tag keys are normalized to UPPER_SNAKE_CASE and how axis keys are validated against the six defined axes. This establishes the canonical lookup mechanism (_AXIS_LOOKUP) and validation entry points used throughout the tagging system.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- normalize_key (lines 195-209) converts Title Case, kebab-case, snake_case, lowercase to UPPER_SNAKE_CASE; returns "" for non-string/empty input
- _AXES tuple (lines 186-193) defines six axes: process, geometry_kind, material_family, machine_context, output_intent
- _AXIS_LOOKUP (line 217) maps normalized axis names to canonical lowercase names using normalize_key
- validate_axis_key (lines 268-276) returns canonical axis name or raises TaxonomyError if unknown
- VALUE_LIST_BY_AXIS dict begins at line 220 for allowed values per axis
- validate_value_key starts at line 279

## Concepts
- tag key normalization
- axis validation
- taxonomy lookup
- UPPER_SNAKE_CASE

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
