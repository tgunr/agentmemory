---
type: Search
title: Found turboquant/tq configuration entries in Hermes config
description: search_files on /Users/davec/.hermes/profiles/default/config.yaml matched 9 lines
resource: agentmemory://observation/obs_mt9u4jyb_796f95c3f7ee
tags: ["turboquant model configuration", "model switching script tq_switch.sh", "Hermes config.yaml", "search"]
timestamp: 2026-08-26T08:31:34.398771+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

A file search for turboquant/tq model switcher patterns found 9 matches in the Hermes default config.yaml, revealing configured model aliases tq14 and tq27 that invoke tq_switch.sh, plus a turboquant section with default model paths pointing to Qwen3-14B-tq4 and Qwen3.8-27B-tq4-g64 checkpoints.

## Facts
- Pattern matched: turboquant|tq08|tq14|tq27
- File: /Users/davec/.hermes/profiles/default/config.yaml
- Line 55-56: tq14 runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- Line 60-61: tq27 runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- Line 116: turboquant section present
- Line 119: default_model points to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Line 120: name is turboquant
- Line 122 references /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Line 124 references /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64

## Concepts
- turboquant model configuration
- model switching script tq_switch.sh
- Hermes config.yaml

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
