---
type: FileRead
title: Category Taxonomy — CNC & Laser Design Assets
description: Read CATEGORY_TAXONOMY.md design spec on feature/classification branch
resource: agentmemory://observation/obs_mupy5zev_ca9f5847e0a5
tags: ["category taxonomy", "orthogonal classification axes", "CNC laser design asset tagging", "JSON sidecar metadata", "fileread"]
timestamp: 2026-10-01T19:48:40.706716+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

Read the Category Taxonomy design document that defines the classification schema for CNC/laser design files. It establishes a 5-axis orthogonal tagging system consumed by child tasks t_5dcb6595 (editable tags + persistence) and t_f8d7ce26 (similar-file feedback), specifying normalization rules, ambiguous/conflict handling, and the JSON sidecar data contract.

## Facts
- Taxonomy has 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent
- Tag format is (axis, value) with UPPER_SNAKE_CASE stable keys and title-case labels
- Empty classification is {} (no UNCATEGORIZED synthetic tag); UI treats empty as needs user input
- Data contract: per-file JSON sidecar alongside .xmp or .imgtagplus.json with derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Conflicting scores emit both tags; edit picks primary and deletes the other; deleted axis persisted as user_deleted
- Score below threshold (default 0.25 in app.py) suppresses all derived axes

## Concepts
- category taxonomy
- orthogonal classification axes
- CNC laser design asset tagging
- JSON sidecar metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
