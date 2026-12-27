---
type: file_edit
title: Added references and reusable scripts to SKILL.md
description: turboquant-mlx-serving skill documentation updated
resource: agentmemory://observation/obs_mt9zbu0i_97ed16ea5314
tags: ["MLX serving", "turboquant_mlx.serve", "tq_switch.sh", "launchd plist", "multi-model wiring", "tq_switch.sh", "turboquant-serve.sh", "file_edit"]
timestamp: 2026-08-26T10:57:12.112233+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A documentation patch added two bullet points to the References section of the turboquant-mlx-serving SKILL.md. The first references the Qwen3-8B install diffs; the second documents reusable shell scripts and the launchd plist for serving multiple model sizes (8B/14B/27B) on a 32 GB Mac, including port mutual-exclusion on :8000 and standalone :8008.

## Facts
- Patched /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md via replace mode
- Added reference to references/qwen3-8b-tq4.md covering tq_switch.sh and provider/quick-command diffs from the 8B install
- Added note about reusable scripts at /Users/davec/MCP_Local/turboquant-mlx-work/: tq_switch.sh, turboquant-serve.sh, com.turboquant.serve.plist at ~/Library/LaunchAgents/
- Instruction: when adding a new model size, only edit the MODELS array in tq_switch.sh and the default marker

## Concepts
- MLX serving
- turboquant_mlx.serve
- tq_switch.sh
- launchd plist
- multi-model wiring
- tq_switch.sh
- turboquant-serve.sh

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 4 · Confidence: 1_
