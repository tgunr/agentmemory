---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_muqluaac_7e769a671ae8
tags: ["CNC laser design taxonomy", "classification axes", "file tagging system", "JSON sidecar metadata", "fileread"]
timestamp: 2026-10-02T06:51:25.711558+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 7
confidence: 1
---
# Summary

Read the category taxonomy design document that establishes a 5-axis classification system for CNC and laser design files. The document outlines stable taxonomy keys, normalization rules for ambiguous/missing classifications, and the JSON sidecar data contract used by child tasks for tag persistence and feedback loops.

## Facts
- File defines a CNC/laser design asset taxonomy with 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Status: design artifact on feature/classification branch; consumers are child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Taxonomy v0.1 uses UPPER_SNAKE_CASE stable keys with title-case labels; example values include PROFILE_CUT, POCKET_MILL, INNER_POCKET, WOOD_SOFT, LASER_CO2, PRODUCTION, etc.
- Normalization rules: empty classification is {} (not UNCATEGORIZED); default score threshold 0.25 in app.py; ambiguous files may emit two process tags with user_confirmed primary and user_deleted suppression
- Data contract specifies per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans fields

## Concepts
- CNC laser design taxonomy
- classification axes
- file tagging system
- JSON sidecar metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 7 · Confidence: 1_
