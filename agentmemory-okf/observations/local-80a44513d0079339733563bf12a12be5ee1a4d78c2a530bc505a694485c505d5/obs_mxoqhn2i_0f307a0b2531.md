---
type: Observation
title: QA Report Generation - Gold-on-Black Rendering
description: Summary of rendering failures for task t_aa4dba71
resource: agentmemory://observation/obs_mxoqhn2i_0f307a0b2531
tags: ["QA reporting", "gold-on-black rendering", "asset auditing", "rendering failure analysis", "observation"]
timestamp: 2026-12-15T13:25:08.490221+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 5
confidence: 1
---
# Summary

A Python script was used to aggregate rendering results from various JSON state files and screenshots. It generated a markdown QA report identifying specific asset failures where the gold-on-black renderer failed to produce the intended contrast, often due to source images being photographs or pure whites instead of linework.

## Facts
- 238 / 242 cards passed; 4 cards failed across 3 source assets.
- Failure 1 (High): MonsteryPodkladki (dxf) results in an empty black box because the source thumb is 100% white.
- Failure 2 (Medium): Flow (png) results in a solid gold panel because the source is a grey photo/gradient rather than linework.
- Failure 3 (Medium): Layered (png) results in 100% gold and 0% black because the source is a full-colour photograph.
- QA run performed on 2026-12-15 against production for https://carltoncrafted.com/designs/.

## Concepts
- QA reporting
- gold-on-black rendering
- asset auditing
- rendering failure analysis

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_aa4dba71/data/final-rows.json`

_Importance: 5 · Confidence: 1_
