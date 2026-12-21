---
type: FileRead
title: Read tags.py tag taxonomy and axis config
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py (lines 150-226+)
resource: agentmemory://observation/obs_muqifk9q_72b291af12ea
tags: ["Python tag taxonomy module", "UPPER_SNAKE_CASE key normalization", "CRUD layer validation", "YAML config mirrored in source", "fileread"]
timestamp: 2026-10-02T05:15:59.962335+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Read a section of imgtagplus/tags.py showing the end of a free-form tag list and the start of a structured taxonomy module. The module defines canonical axes, a key normalizer, lookup maps, and per-axis allowed value lists, all mirrored from CATEGORY_CONFIG.yaml so the CRUD layer can validate tags without reading YAML from disk.

## Facts
- File contains photography/concept tag lists ending at line 177
- Taxonomy axes mirrored from CATEGORY_CONFIG.yaml: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key(raw) converts Title Case, kebab-case, snake_case, lowercase to UPPER_SNAKE_CASE; returns "" for non-string/empty
- AXES tuple re-exports _AXES; _AXIS_LOOKUP maps normalized keys to canonical lowercase names
- VALUE_LIST_BY_AXIS dict begins with process axis values: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Mirroring YAML in Python avoids YAML dependency and disk access in the CRUD validation layer

## Concepts
- Python tag taxonomy module
- UPPER_SNAKE_CASE key normalization
- CRUD layer validation
- YAML config mirrored in source

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
