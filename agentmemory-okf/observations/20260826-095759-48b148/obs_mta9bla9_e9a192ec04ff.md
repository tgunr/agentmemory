---
type: FileRead
title: Read tail of turboquant-mlx-serving SKILL.md
description: Lines 338-348 of 348-line skill doc
resource: agentmemory://observation/obs_mta9bla9_e9a192ec04ff
tags: ["CRLF line endings", "reasoning models", "Qwen3", "turboquant-mlx-serving", "fileread"]
timestamp: 2026-08-26T15:36:56.958716+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

Read the final 12 lines of the turboquant-mlx-serving skill documentation, covering two operational gotchas (CRLF breaking bash, reasoning models empty content) and a references section listing reusable scripts and supporting docs.

## Facts
- File: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md (348 lines total, 20064 bytes)
- Documents that CRLF line endings break bash scripts; fix with tr -d '\r' and bash -n validation
- Documents that Qwen3-series reasoning models emit empty content until thinking phase ends; bump max_tokens and check finish_reason: stop
- References section points to references/tq-serve-flags.md, references/multi-model-wiring.md, references/qwen3-8b-tq4.md
- Reusable scripts live at /Users/davec/MCP_Local/turboquant-mlx-work/: tq_switch.sh, turboquant-serve.sh, com.turboquant.serve.plist at ~/Library/LaunchAgents/

## Concepts
- CRLF line endings
- reasoning models
- Qwen3
- turboquant-mlx-serving

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 3 · Confidence: 1_
