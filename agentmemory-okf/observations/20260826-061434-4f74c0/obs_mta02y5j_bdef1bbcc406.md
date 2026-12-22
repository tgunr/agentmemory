---
type: Search
title: config.yaml quick_commands configuration found
description: Searched for quick_commands and tq/tg patterns in /Users/davec/.hermes
resource: agentmemory://observation/obs_mta02y5j_bdef1bbcc406
tags: ["configuration file search", "quick commands", "shell command configuration", "search"]
timestamp: 2026-08-26T11:18:17.188826+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

A search for quick_commands and tq/tg pattern matches in /Users/davec/.hermes found config.yaml with a defined quick_commands section. The section maps shortcut names (tq14, tq27) to shell commands that invoke turboquant model switching scripts, plus route and llamacpp-swap commands for routing and model swapping.

## Facts
- Found 17 total matches across config files
- File /Users/davec/.hermes/config.yaml contains a quick_commands section starting at line 621
- quick_commands includes route, llamacpp-swap, tq14, tq27, and reset commands
- tq14 runs: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14
- tq27 runs: bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27
- route command executes python3 model-selection-routing/router.py
- llamacpp-swap runs bash ~/.hermes/scripts/swap-llamacpp-model.sh with type: exec

## Concepts
- configuration file search
- quick commands
- shell command configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
