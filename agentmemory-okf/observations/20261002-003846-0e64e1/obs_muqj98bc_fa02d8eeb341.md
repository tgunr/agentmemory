---
type: FileRead
title: Read tags.py - CLIP tag vocabulary and taxonomy module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqj98bc_fa02d8eeb341
tags: ["CLIP zero-shot image tagging", "tag vocabulary", "taxonomy contract", "four-level precedence merge", "feedback_for_future_scans", "fileread"]
timestamp: 2026-10-02T05:39:04.148627+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

The agent read tags.py, which contains a curated tag vocabulary for CLIP zero-shot image tagging plus a taxonomy CRUD layer. The ~600 tags span practical categories relevant to digital-asset-management workflows, and the second half enforces tag validation, precedence merging, and produces feedback artifacts for learning from human corrections.

## Facts
- Module defines TAGS: list[str] with ~600 curated tags for CLIP zero-shot image tagging, organized by category (objects, animals, nature, etc.)
- Implements taxonomy contract: five orthogonal axes, validation of user/analyzer tags, four-level precedence merge, and feedback_for_future_scans artifact
- Editable-category CRUD layer is defined by CATEGORY_TAXONOMY.md
- File uses `from __future__ import annotations` and imports re, datetime, typing modules

## Concepts
- CLIP zero-shot image tagging
- tag vocabulary
- taxonomy contract
- four-level precedence merge
- feedback_for_future_scans

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
