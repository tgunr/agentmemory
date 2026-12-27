---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_mupysnp9_a3befa082bfa
tags: ["Category taxonomy", "Orthogonal axes tagging", "JSON sidecar", "User overrides and deletions", "CNC laser design assets", "fileread"]
timestamp: 2026-10-01T20:06:18.616286+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 6
confidence: 1
---
# Summary

Read the category taxonomy markdown file defining the tagging schema for CNC/laser design assets. The document establishes a 5-axis orthogonal taxonomy, normalization rules for ambiguous/missing classifications, and a JSON sidecar data contract consumed by child tasks for editable tag persistence and similar-file feedback.

## Facts
- Document is a design artifact on branch feature/classification with no classifier pipeline yet
- Taxonomy defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Tags are (axis, value) pairs in UPPER_SNAKE_CASE keys with title-case labels
- Process values include PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Data contract specifies per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans
- Normalization rules: empty classification is {} (not UNCATEGORIZED); score below threshold 0.25 suppresses derived tags
- Consumers are child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)

## Concepts
- Category taxonomy
- Orthogonal axes tagging
- JSON sidecar
- User overrides and deletions
- CNC laser design assets

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 6 · Confidence: 1_
