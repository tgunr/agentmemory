---
type: CommandRun
title: Git show commit 2f735fc: category taxonomy design
description: Design-only commit defining 5-axis taxonomy and editable-tag data contract
resource: agentmemory://observation/obs_mupvuo6h_32bfaa615458
tags: ["category taxonomy", "editable-tag contract", "CNC/laser assets", "JSON sidecar", "taxonomy design", "commandrun"]
timestamp: 2026-10-01T18:43:53.704376+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 7
confidence: 1
---
# Summary

Inspected commit 2f735fc which introduces the category taxonomy and editable-tag contract for CNC/laser assets as design-only work. It establishes five orthogonal axes with value lists, precedence and deletion semantics, and a JSON sidecar data contract intended for child tasks t_5dcb6595 and t_f8d7ce26, without implementing any classifier pipeline.

## Facts
- Commit 2f735fc by Dave Carlton: "design: category taxonomy and editable-tag contract for CNC/laser assets"
- Defines 5 orthogonal axes: process, geometry_kind, material_family, machine_context, output_intent with UPPER_SNAKE_CASE keys
- Documents normalization rules, ambiguous/missing classification handling, and precedence (user_tags > derived_tags; user_deletions suppress)
- JSON sidecar spec includes derived_tags (with confidence), user_tags (confirmed_by + set_at_utc), user_deletions, user_overrides, feedback_for_future_scans
- CATEGORY_CONFIG.yaml added as runtime reference artifact (not loaded by runtime yet)
- CATEGORY_TAXONOMY.md added (91 insertions); total 2 files, 180 insertions
- No classifier pipeline implemented; design only
- Refs: t_d99dd92e -> t_5dcb6595, t_f8d7ce26

## Concepts
- category taxonomy
- editable-tag contract
- CNC/laser assets
- JSON sidecar
- taxonomy design

## Files
- `CATEGORY_CONFIG.yaml`
- `CATEGORY_TAXONOMY.md`

_Importance: 7 · Confidence: 1_
