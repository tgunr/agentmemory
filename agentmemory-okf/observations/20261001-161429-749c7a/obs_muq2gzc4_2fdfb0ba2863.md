---
type: FileRead
title: Read tag taxonomy and normalization logic in tags.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py lines 163-243
resource: agentmemory://observation/obs_muq2gzc4_2fdfb0ba2863
tags: ["tag normalization", "taxonomy axes", "UPPER_SNAKE_CASE", "VALUE_LIST_BY_AXIS", "imgtagplus", "fileread"]
timestamp: 2026-10-01T21:49:12.287634+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read a portion of tags.py in the imgtagplus-fork project, revealing descriptive tag word lists and a taxonomy configuration system. The file defines canonical axes, a key normalization function to UPPER_SNAKE_CASE, a case-insensitive axis lookup, and per-axis allowed value lists used by the CRUD layer for validation without YAML dependencies.

## Facts
- Lines 163-177 contain descriptive word lists for tags (technology, art, health, business, family, spirituality, luxury, texture, age, size, crowd, mood, drama).
- _AXES tuple defines canonical axis names: process, geometry_kind, material_family, machine_context, output_intent.
- normalize_key(raw) converts user/analyzer-supplied tag keys to UPPER_SNAKE_CASE by splitting on non-alphanumeric runs; returns "" for non-string/empty input.
- _AXIS_LOOKUP maps normalized axis keys to canonical lowercase names for case-insensitive lookup.
- VALUE_LIST_BY_AXIS defines allowed UPPER_SNAKE values per axis, e.g. process includes PROFILE_CUT, POCKET_MILL, ENGRAVE; material_family includes WOOD, ACRYLIC, STEEL, etc.
- Comments note the taxonomy mirrors CATEGORY_CONFIG.yaml so the CRUD layer can validate without a YAML dependency or disk access.

## Concepts
- tag normalization
- taxonomy axes
- UPPER_SNAKE_CASE
- VALUE_LIST_BY_AXIS
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
