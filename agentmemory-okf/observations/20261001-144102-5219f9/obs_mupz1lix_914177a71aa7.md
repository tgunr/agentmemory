---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design artifact
description: cat CATEGORY_TAXONOMY.md in imgtagplus-fork repo
resource: agentmemory://observation/obs_mupz1lix_914177a71aa7
tags: ["Category taxonomy", "CNC laser design asset classification", "orthogonal tagging axes", "JSON sidecar metadata", "user overrides and deletions", "feedback for future scans", "fileread"]
timestamp: 2026-10-01T20:13:15.699819+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the CATEGORY_TAXONOMY.md design document which defines a 5-axis orthogonal tagging system for CNC/laser design files. The taxonomy specifies stable UPPER_SNAKE_CASE keys, title-case labels, normalization rules, and a JSON sidecar data contract for derived tags, user tags, deletions, overrides, and feedback for future similar-file scans.

## Facts
- File read: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- process tags: PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, STENCIL
- geometry_kind tags: CONTOUR_PROFILE, INNER_POCKET, THROUGH_HOLE, SLOT, TEXT_GLYPH, DECORATIVE_PATTERN, SIGN_PANEL, FITTING_PAIR
- Data contract uses per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Status: design artifact on feature/classification branch; consumers are child tasks t_5dcb6595 and t_f8d7ce26

## Concepts
- Category taxonomy
- CNC laser design asset classification
- orthogonal tagging axes
- JSON sidecar metadata
- user overrides and deletions
- feedback for future scans

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
