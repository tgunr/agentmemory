---
type: file_edit
title: Consolidated turboquant model port entries into single mutual-exclusion entry
description: Replaced per-model table rows with combined 14B/27B entry on port :8000
resource: agentmemory://observation/obs_mt926sll_62d38fe8e5f6
tags: ["model server mutual exclusion", "LLM port configuration", "turboquant-mlx", "tq_switch.sh", "file_edit"]
timestamp: 2026-08-25T19:29:29.669916+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

A patch edit consolidated two separate model server entries in turboquant-mlx.md into a single combined row indicating that both 14B and 27B models share port :8000 with mutual exclusion. This reflects that only one model should run concurrently on a 32GB Mac, with tq_switch.sh managing process switching by killing any running turboquant serve instance before starting another.

## Facts
- File modified: /Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md
- Old entry: 14B (qwen3-14b-tq4) on :8080 with 128K native context, YaRN factor 4.0
- Old entry: 27B (Qwen3.8-27B-tq4-g64) on :8083 with 256K true window context
- New entry: All (14B / 27B, mutual exclusion) on :8000, referencing per-model entries
- Mutual exclusion enforced by tq_switch.sh at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Only one model should run at a time on a 32GB Mac
- Patch applied successfully; lint skipped for .md files

## Concepts
- model server mutual exclusion
- LLM port configuration
- turboquant-mlx
- tq_switch.sh

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 5 · Confidence: 1_
