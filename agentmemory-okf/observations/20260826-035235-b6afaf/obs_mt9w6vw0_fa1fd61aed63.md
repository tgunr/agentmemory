---
type: FileRead
title: Read Hermes config section with TurboQuant switch commands
description: offset=61 limit=12 on config.yaml, lines 61-72 of 185
resource: agentmemory://observation/obs_mt9w6vw0_fa1fd61aed63
tags: ["Hermes profile config", "TurboQuant model switching", "exec command entries", "fileread"]
timestamp: 2026-08-26T09:29:22.413650+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read lines 61-72 of the Hermes profile config.yaml, revealing three exec-type entries (tq27, tq08, tq08-stop) that invoke a shell script to switch the live TurboQuant model serving between 27B, 8B, and stop states. This shows how model serving is orchestrated via Hermes config entries.

## Facts
- File: /Users/davec/.hermes/profiles/default/config.yaml, 6330 bytes, 185 total lines
- tq27: exec command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27, description "Switch live TurboQuant serve to 27B"
- tq08: exec command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 8, description "Switch live TurboQuant serve to 8B"
- tq08-stop: exec command bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh stop
- Read truncated, hint suggests offset=73 to continue

## Concepts
- Hermes profile config
- TurboQuant model switching
- exec command entries

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
