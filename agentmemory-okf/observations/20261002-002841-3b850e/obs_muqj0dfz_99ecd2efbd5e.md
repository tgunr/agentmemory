---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: Fork repo CNC/laser design asset classification taxonomy
resource: agentmemory://observation/obs_muqj0dfz_99ecd2efbd5e
tags: ["Category taxonomy", "CNC laser design assets", "Orthogonal classification axes", "JSON sidecar", "User overrides and deletions", "fileread"]
timestamp: 2026-10-02T05:32:10.893413+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

Read the category taxonomy markdown defining a 5-axis orthogonal classification system for CNC and laser design files, including stable UPPER_SNAKE_CASE keys, normalization rules, ambiguous handling, and the JSON sidecar data contract consumed by child tasks t_5dcb6595 and t_f8d7ce26.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
- Status: design artifact, no classifier pipeline yet, on branch feature/classification
- 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Process keys: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Data contract uses per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Consumer child tasks: t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Empty classification is {} not UNCATEGORIZED; score below 0.25 threshold suppresses derived tags
- File content truncated at line 70 during read

## Concepts
- Category taxonomy
- CNC laser design assets
- Orthogonal classification axes
- JSON sidecar
- User overrides and deletions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
