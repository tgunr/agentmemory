---
type: file_edit
title: Added port mismatch and background launch pitfalls to turboquant-mlx SKILL.md
description: Patch to /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
resource: agentmemory://observation/obs_mt9ujgfs_dbecbe6cdf14
tags: ["MLX model serving", "turboquant provider port verification", "Hermes terminal background mode vs nohup", "SKILL.md documentation", "file_edit"]
timestamp: 2026-08-26T08:43:09.684980+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A patch operation appended two new pitfall entries to the turboquant-mlx-serving skill documentation. The entries cover verifying live serve ports before trusting provider config and using Hermes terminal background mode instead of nohup for long-running serves. The edit was successful with no lint issues.

## Facts
- Added pitfall: config-declared port may be dead while live serve runs on a different port; includes bash probe loop and pgrep command
- Added pitfall: Hermes terminal rejects nohup/setsid; use terminal(background=true, notify_on_complete=true) then process(action='poll')
- Patch succeeded; lint skipped for .md files

## Concepts
- MLX model serving
- turboquant provider port verification
- Hermes terminal background mode vs nohup
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
