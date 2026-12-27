---
type: FileRead
title: Read taxonomy axes and tag lists from tags.py
description: sed lines 150-256 of imgtagplus/tags.py
resource: agentmemory://observation/obs_muqjjs64_eb96cf7d3571
tags: ["taxonomy axes", "UPPER_SNAKE_CASE normalization", "CRUD layer validation", "CATEGORY_CONFIG.yaml mirroring", "fileread"]
timestamp: 2026-10-02T05:47:16.442304+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

The terminal command read lines 150-256 of imgtagplus/tags.py, revealing the module's taxonomy configuration: canonical axis names, the normalize_key() helper for UPPER_SNAKE_CASE key normalization, and per-axis allowed value lists. This mirrored configuration lets the CRUD layer validate tags without depending on YAML files at runtime.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- _AXES tuple defines five axes: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key(raw) converts Title Case, kebab-case, snake_case, and lowercase input to UPPER_SNAKE_CASE; returns "" for non-string/empty input
- AXES is a public re-export of _AXES; _AXIS_LOOKUP maps normalized keys to canonical lowercase names
- VALUE_LIST_BY_AXIS maps axes to allowed UPPER_SNAKE value tuples (process, geometry_kind, material_family partially shown before truncation)
- Taxonomy is mirrored from CATEGORY_CONFIG.yaml so the CRUD layer can validate without YAML disk access

## Concepts
- taxonomy axes
- UPPER_SNAKE_CASE normalization
- CRUD layer validation
- CATEGORY_CONFIG.yaml mirroring

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
