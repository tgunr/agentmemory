---
type: FileRead
title: Read taxonomy_summary() in imgtagplus/tags.py
description: Lines 601-623 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq321ij_b9e29b58a3b3
tags: ["taxonomy serialization", "JSON API response", "imgtagplus tags module", "fileread"]
timestamp: 2026-10-01T22:05:34.886768+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read the tail of imgtagplus/tags.py revealing taxonomy_summary(), which serializes the full taxonomy (axes with labeled values, precedence ranking, and derived confidence threshold) into a dict for UI consumption. This defines the public shape of taxonomy data exposed to the frontend.

## Facts
- Function taxonomy_summary() -> dict[str, Any] defined at line 601
- Returns JSON-friendly structure with "axes", "precedence", and "derived_confidence_threshold" keys
- Precedence order: user_confirmed, user_override, user_unvetted, derived
- Axes built from AXES list, using label_for() and VALUE_LIST_BY_AXIS[axis] for values
- File is 623 total lines, 27168 bytes, read via offset 601 limit 23

## Concepts
- taxonomy serialization
- JSON API response
- imgtagplus tags module

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
