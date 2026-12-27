---
type: CommandRun
title: Read taxonomy and category config in imgtagplus-fork
description: cd /Users/davec/Desktop/DXF/imgtagplus-fork and cat CATEGORY_TAXONOMY.md, CATEGORY_CONFIG.yaml, tests/conftest.py, tagger.py lines 121-340
resource: agentmemory://observation/obs_mupyxj2n_844643b2d59c
tags: ["CNC laser design taxonomy", "orthogonal category axes", "JSON sidecar metadata", "user tags and overrides persistence", "commandrun"]
timestamp: 2026-10-01T20:10:05.898188+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

A terminal command displayed CATEGORY_TAXONOMY.md and began showing other project files. The taxonomy defines a 5-axis classification system for CNC/laser design files where each tag is an (axis, value) pair, with rules for user overrides, deletions, and empty classifications ({}). The output was truncated before revealing CATEGORY_CONFIG.yaml, tests/conftest.py, and tagger.py contents.

## Facts
- Command read CATEGORY_TAXONOMY.md describing CNC & laser design asset taxonomy with 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Taxonomy keys are UPPER_SNAKE_CASE stable identifiers; labels are title-case; tags are (axis, value) pairs
- Process axis values include PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Data contract defines per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Output truncated; CATEGORY_CONFIG.yaml, tests/conftest.py, and tagger.py lines 121-340 content not fully visible
- Files are on feature/classification branch; status is design artifact with no classifier pipeline yet

## Concepts
- CNC laser design taxonomy
- orthogonal category axes
- JSON sidecar metadata
- user tags and overrides persistence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/conftest.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`

_Importance: 5 · Confidence: 1_
