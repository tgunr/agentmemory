---
type: FileRead
title: Read tags.py lines 150-214: tag list and axis taxonomy
description: imgtagplus-fork Python tagging module
resource: agentmemory://observation/obs_muqo0mrd_a003f9eac576
tags: ["Python tag taxonomy", "UPPER_SNAKE_CASE normalization", "imgtagplus DXF image tagging", "タクソノミー軸 定義", "fileread"]
timestamp: 2026-10-02T07:52:21.047149+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read the middle section of tags.py, revealing the close of a large concept/tag vocabulary and the start of the taxonomy axis system. The file defines canonical axes and a key normalization utility, indicating a structured tag validation layer that avoids YAML dependencies. Output is truncated; more axis/lookup configuration follows at offset 215.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Total file: 682 lines, 29290 bytes, not binary
- Read offset 150 with limit 65, showing lines 150-214; truncated, hint: use offset=215 to continue
- Lines 150-177 contain the end of a photography/concept tag string list (e.g., "underwater photography", "rule of thirds", "travel", "dreamy")
- _AXES tuple defines canonical axis names in presentation order: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key(raw) converts Title Case, kebab-case, snake_case, or lowercase tag keys to UPPER_SNAKE_CASE by splitting on non-alphanumeric runs; returns "" for non-string/empty input
- AXES is a public re-export of _AXES for module-level consumers like _AXIS_LOOKUP
- Comment notes taxonomy axes mirror CATEGORY_CONFIG.yaml so the CRUD layer validates without YAML dependency or disk access

## Concepts
- Python tag taxonomy
- UPPER_SNAKE_CASE normalization
- imgtagplus DXF image tagging
- タクソノミー軸 定義

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
