---
type: CommandRun
title: Compare metric files for drift
description: Analyzing differences between cand_nearest.json and final_metrics.json
resource: agentmemory://observation/obs_mxoo9agx_b186883bae0a
tags: ["metric drift", "coverage (cov)", "ink50", "data validation", "commandrun"]
timestamp: 2026-12-15T12:22:39.681556+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

A Python script was executed to diff two JSON metric files. It identified 224 records where coverage or ink50 metrics deviated significantly, suggesting a change in how metrics are being calculated or assigned.

## Facts
- 224 items showed significant divergence in coverage (cov) or ink50 metrics.
- Divergence threshold: coverage difference > 0.02 or ink50 difference > 5.
- Changes often involve shifts in coverage and ground truth values.
- Files being compared: cand_nearest.json and final_metrics.json.

## Concepts
- metric drift
- coverage (cov)
- ink50
- data validation

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/cand_nearest.json`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/final_metrics.json`

_Importance: 5 · Confidence: 1_
