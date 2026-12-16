---
type: CommandRun
title: Compare ink rendering algorithms
description: Python script comparing experiment.py and goldmap.py outputs
resource: agentmemory://observation/obs_mxoo9nqx_1ba77fbfbce4
tags: ["ink rendering", "image coverage", "luminance mapping", "regression testing", "commandrun"]
timestamp: 2026-12-15T12:22:56.889332+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

The user ran a comparison script to evaluate the discrepancy between the existing ink application logic and the new goldmap rendering implementation. The results show that the new method significantly improves coverage (from ~11% to ~25%) but results in large pixel-level differences (maxdiff 178).

## Facts
- Comparison between legacy 'experiment' ink application and new 'goldmap' rendering.
- Old gain: 1.0, Coverage: 0.116; New gain: 1.0, Coverage: 0.257.
- Maximum difference between old and new ink values is 178.
- The new 'goldmap.ink_table' produces different coverage (0.257 vs 0.116) despite similar gain.

## Concepts
- ink rendering
- image coverage
- luminance mapping
- regression testing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/experiment.py`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/goldmap.py`

_Importance: 5 · Confidence: 1_
