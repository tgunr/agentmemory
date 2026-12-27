---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: CNC & laser design asset category taxonomy on feature/classification
resource: agentmemory://observation/obs_mupuni2p_849fa0a7d7f1
tags: ["category taxonomy", "orthogonal axes classification", "CNC & Laser Design Assets", "JSON sidecar", "derived_tags vs user_tags", "confidence threshold", "fileread"]
timestamp: 2026-10-01T18:10:19.581325+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_TAXONOMY.md design document describing a 5-axis orthogonal classification system for CNC and laser design files. The taxonomy defines stable UPPER_SNAKE_CASE keys for process, geometry_kind, material_family, machine_context, and output_intent, plus normalization rules for confidence thresholds, user overrides, deletions, and empty classifications. A JSON sidecar data contract is specified for child task t_5dcb6595 to persist derived and user tags.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
- Status: design artifact, no classifier pipeline yet, branch feature/classification
- Consumers: child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Each tag is an (axis, value) pair; UPPER_SNAKE_CASE keys are stable, labels are title-case and may change
- Empty classification is {} (not UNCATEGORIZED); UI treats empty as needs user input
- Default score threshold is 0.25 in app.py; below it, no derived process and other axes suppressed
- Data contract uses per-file JSON sidecar alongside .xmp or .imgtagplus.json with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Normalization rule: ambiguous file may emit two process tags; user confirmation selects primary (user_confirmed); deleted axis persisted (user_deleted)

## Concepts
- category taxonomy
- orthogonal axes classification
- CNC & Laser Design Assets
- JSON sidecar
- derived_tags vs user_tags
- confidence threshold

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
