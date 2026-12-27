---
type: discovery
title: Found CNC/laser asset taxonomy structure in tags.py and CATEGORY_TAXONOMY.md
description: imgtagplus-fork codebase exploration of AXES definitions and taxonomy docs
resource: agentmemory://observation/obs_muqiha0d_1a033c87452c
tags: ["orthogonal axis-value taxonomy", "UPPER_SNAKE_CASE stable keys", "iter_axis_values", "taxonomy_summary", "CNC/laser design asset classification", "CATEGORY_TAXONOMY.md", "discovery"]
timestamp: 2026-10-02T05:17:19.977755+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Searched the imgtagplus codebase for AXES definitions and taxonomy functions, finding _AXES/AXES in tags.py along with iter_axis_values and taxonomy_summary. Also discovered CATEGORY_TAXONOMY.md documenting a 5-axis orthogonal taxonomy for CNC/laser design assets with UPPER_SNAKE_CASE keys and normalization rules. This establishes the existing tagging architecture before any classifier pipeline is built.

## Facts
- _AXES and AXES are defined in imgtagplus/tags.py at lines 186 and 214 respectively; AXES referenced at lines 272, 448, 570
- iter_axis_values(axis) at tags.py:655 returns VALUE_LIST_BY_AXIS[validate_axis_key(axis)]; taxonomy_summary() at tags.py:660 builds JSON-friendly structure of axes with labels and values
- docs/ contains API.md, ARCHITECTURE.md, MODELS.md, OPERATIONS.md
- CATEGORY_TAXONOMY.md defines 5 orthogonal axes for CNC/laser design assets: process, geometry_kind, material_family, machine_context, output_intent
- Taxonomy uses UPPER_SNAKE_CASE stable keys with title-case labels; tags are (axis, value) pairs
- Taxonomy status is design artifact with no classifier pipeline yet; consumers are child tasks t_5dcb6595 and t_f8d7ce26
- Empty classification is {} not UNCATEGORIZED; score below threshold 0.25 suppresses derived process tags

## Concepts
- orthogonal axis-value taxonomy
- UPPER_SNAKE_CASE stable keys
- iter_axis_values
- taxonomy_summary
- CNC/laser design asset classification
- CATEGORY_TAXONOMY.md

## Files
- `imgtagplus/tags.py`
- `CATEGORY_TAXONOMY.md`
- `docs/`

_Importance: 5 · Confidence: 1_
