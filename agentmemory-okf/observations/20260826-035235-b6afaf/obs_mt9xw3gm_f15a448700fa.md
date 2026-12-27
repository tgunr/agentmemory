---
type: FileRead
title: Read develop profile config.yaml (lines 658-667)
description: Inspecting command aliases in Hermes develop profile
resource: agentmemory://observation/obs_mt9xw3gm_f15a448700fa
tags: ["config alias", "turboquant mlx", "fileread"]
timestamp: 2026-08-26T10:16:58.243467+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read a slice of the Hermes develop profile config to inspect command alias definitions. The visible block defines turboquant-mlx-work switch commands (tq27, tq08, tq08-stop) and begins a reset alias. Read was truncated; continuation available at offset 668.

## Facts
- File: /Users/davec/.hermes/profiles/develop/config.yaml (1039 lines, 25598 bytes)
- Lines 658-667 show aliases: tq27, tq08, tq08-stop, reset
- tq27 runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- tq08 runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8
- tq08-stop runs bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop

## Concepts
- config alias
- turboquant mlx

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 2 · Confidence: 1_
