---
type: FileRead
title: Read CATEGORY_TAXONOMY.md design document
description: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md
resource: agentmemory://observation/obs_muqnw4x4_f3a78bb48aba
tags: ["category taxonomy", "CNC laser design assets", "orthogonal tagging axes", "JSON sidecar data contract", "fileread"]
timestamp: 2026-10-02T07:48:51.301443+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

Read the category taxonomy design document that establishes the classification schema for CNC and laser design assets. The document outlines five orthogonal tagging axes, normalization rules, missing/ambiguous handling, and the JSON sidecar data contract consumed by child tasks for tag persistence and feedback-driven re-scanning.

## Facts
- Document defines a 5-axis orthogonal taxonomy for CNC/laser design files: process, geometry_kind, material_family, machine_context, output_intent
- Tags use (axis, value) pairs with UPPER_SNAKE_CASE keys and title-case labels; keys are stable
- Consumers are child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback influence)
- Data contract specifies per-file JSON sidecar with derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans
- Empty classification is {} (not UNCATEGORIZED); score below threshold 0.25 suppresses derived process tags
- File content was truncated at line 70 during read

## Concepts
- category taxonomy
- CNC laser design assets
- orthogonal tagging axes
- JSON sidecar data contract

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
