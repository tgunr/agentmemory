---
type: FileRead
title: Read imgtagplus/tags.py CLIP tag vocabulary and taxonomy contract
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqni7cj_ff4b6f112b9b
tags: ["CLIP zero-shot image tagging", "tag vocabulary / taxonomy", "four-level precedence merge", "feedback_for_future_scans", "CATEGORY_TAXONOMY.md", "fileread"]
timestamp: 2026-10-02T07:38:01.262888+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read the top portion of tags.py, which curates a ~600-tag vocabulary for CLIP zero-shot image tagging and implements the editable-category CRUD/taxonomy contract. The module exposes tag validation, a four-level precedence merge, and a feedback artifact used by downstream scans to incorporate human corrections. This establishes the core tagging taxonomy architecture for the imgtagplus-fork project.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Module defines TAGS: list[str] with ~600 tags organized by category (people, animals, vehicles, buildings, nature, objects, etc.)
- Implements taxonomy contract per CATEGORY_TAXONOMY.md: five orthogonal axes, validation of user/analyzer tags, four-level precedence merge
- Defines feedback_for_future_scans artifact for downstream consumers to learn from human corrections
- Uses from __future__ import annotations; content was truncated after approximately line 59

## Concepts
- CLIP zero-shot image tagging
- tag vocabulary / taxonomy
- four-level precedence merge
- feedback_for_future_scans
- CATEGORY_TAXONOMY.md

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
