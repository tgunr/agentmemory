---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_mupxwwbr_a3efd22de440
tags: ["CNC laser design taxonomy", "classification axes", "JSON sidecar format", "user override and deletion workflow", "fileread"]
timestamp: 2026-10-01T19:41:36.803774+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 6
confidence: 1
---
# Summary

Read the CATEGORY_TAXONOMY.md design document which defines a 5-axis orthogonal taxonomy for CNC/laser design assets. The document specifies stable UPPER_SNAKE_CASE keys, normalization rules, missing/ambiguous handling, and a JSON sidecar data contract for child implementation tasks. It matters because it establishes the classification schema and user override/deletion workflow that child tasks t_5dcb6595 and t_f8d7ce26 will implement.

## Facts
- File is a design artifact (no classifier pipeline yet) on branch feature/classification
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Process keys include: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Empty classification is {} (not synthetic UNCATEGORIZED); UI treats empty as needs user input
- Data contract: per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Child tasks consuming this: t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Threshold default 0.25 in app.py; below threshold no derived process and other axes suppressed
- User-deleted axes persisted so future similar-file scans suppress them

## Concepts
- CNC laser design taxonomy
- classification axes
- JSON sidecar format
- user override and deletion workflow

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 6 · Confidence: 1_
