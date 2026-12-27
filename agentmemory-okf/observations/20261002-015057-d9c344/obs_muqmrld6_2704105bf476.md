---
type: CommandRun
title: Inspect app.py processing loop and taxonomy/classification docs
description: Read imgtagplus/app.py lines 330-415 plus CATEGORY_TAXONOMY.md and docs/CLASSIFICATION.md
resource: agentmemory://observation/obs_muqmrld6_2704105bf476
tags: ["CNC taxonomy", "orthogonal axes", "XMP output", "classification design", "commandrun"]
timestamp: 2026-10-02T07:17:19.719072+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The command inspected the main processing loop and two documentation files. The visible app.py section confirms XMP writing, error handling, summary reporting, and exit status behavior. The visible taxonomy documentation establishes a five-axis CNC/laser design taxonomy, while the classification document content was not captured due to output truncation.

## Facts
- app.py processing loop extracts tag names, writes XMP via write_xmp(), tracks success_count, and prints a run summary.
- On processing errors, app.py prompts via _prompt_on_error and can abort the run; final return code is 0 if error_count is 0, otherwise 2.
- CATEGORY_TAXONOMY.md describes a design artifact on feature/classification with no classifier pipeline yet.
- The taxonomy defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, and output_intent.
- The taxonomy states any tag is an (axis, value) pair and that user overrides and feedback comparisons are axis-specific.
- The combined command output was truncated before docs/CLASSIFICATION.md content was visible.

## Concepts
- CNC taxonomy
- orthogonal axes
- XMP output
- classification design

## Files
- `imgtagplus/app.py`
- `CATEGORY_TAXONOMY.md`
- `docs/CLASSIFICATION.md`

_Importance: 5 · Confidence: 1_
