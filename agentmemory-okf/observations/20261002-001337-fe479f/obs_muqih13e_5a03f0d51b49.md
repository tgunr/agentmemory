---
type: FileRead
title: Read imgtagplus/tags.py tag vocabulary head
description: Terminal exploration in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqih13e_5a03f0d51b49
tags: ["CLIP zero-shot image tagging", "tag vocabulary", "taxonomy contract", "CATEGORY_TAXONOMY.md", "四级优先级合并", "fileread"]
timestamp: 2026-10-02T05:17:08.423699+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

Inspected the top of imgtagplus/tags.py to understand the curated CLIP tag vocabulary and taxonomy contract. The file exposes ~600 short-phrase tags grouped by semantic categories and implements validation, precedence merging, and feedback artifacts for downstream learning. Only the file header and beginning of the tag list were visible due to truncation.

## Facts
- Ran sed -n '1,120p' imgtagplus/tags.py plus docs and cache listings
- tags.py defines TAGS: list[str] (~600 tags) for CLIP zero-shot image tagging
- Tags organized by category: Objects, Food & Drink (truncated), and more
- Module implements taxonomy contract: five orthogonal axes, tag validation, four-level precedence merge, feedback_for_future_scans artifact
- References CATEGORY_TAXONOMY.md for the editable-category CRUD layer
- Output was truncated mid Food & Drink section; docs and cache command outputs not visible

## Concepts
- CLIP zero-shot image tagging
- tag vocabulary
- taxonomy contract
- CATEGORY_TAXONOMY.md
- 四级优先级合并

## Files
- `imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
