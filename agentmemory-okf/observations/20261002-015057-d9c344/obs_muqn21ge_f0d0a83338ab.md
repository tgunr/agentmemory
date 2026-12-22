---
type: FileRead
title: Read CNC laser design taxonomy design document
description: /tmp/tax_view.md
resource: agentmemory://observation/obs_muqn21ge_f0d0a83338ab
tags: ["taxonomy design", "CNC laser design classification", "JSON sidecar", "feature/classification", "fileread"]
timestamp: 2026-10-02T07:25:27.131974+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

Read a design taxonomy document for CNC and laser design assets. It defines 5 orthogonal classification axes with stable UPPER_SNAKE_CASE keys, normalization rules, missing/ambiguous handling, and a JSON sidecar data contract consumed by child tasks for tag persistence and feedback.

## Facts
- File path: /tmp/tax_view.md
- Status: design artifact, no classifier pipeline yet, branch feature/classification
- Consumer tasks: t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Process tags: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- Data contract uses per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Empty classification is {} not UNCATEGORIZED; score below 0.25 threshold suppresses derived tags

## Concepts
- taxonomy design
- CNC laser design classification
- JSON sidecar
- feature/classification

## Files
- `/tmp/tax_view.md`

_Importance: 4 · Confidence: 1_
