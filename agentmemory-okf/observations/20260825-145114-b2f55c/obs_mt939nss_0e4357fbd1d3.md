---
type: FileRead
title: Read wire_profiles.py and push_tq_cmds.py scripts
description: Hermes profile wiring for local TurboQuant MLX serves
resource: agentmemory://observation/obs_mt939nss_0e4357fbd1d3
tags: ["TurboQuant MLX", "Hermes profile configuration", "provider wiring", "quick_commands", "ruamel yaml safe edit", "fileread"]
timestamp: 2026-08-25T19:59:43.030683+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Two helper scripts manage Hermes profile integration with local TurboQuant MLX servers. wire_profiles.py performs the full model/provider wiring for develop and ollama profiles, while push_tq_cmds.py propagates the tq14/tq27 quick-switch commands to every other profile except the primary default, preserving existing commands.

## Facts
- wire_profiles.py wires develop profile to Qwen3.8-27B TQ4 and ollama profile to Qwen2.5-14B-Instruct TQ4, both on http://127.0.0.1:8000/v1
- Model IDs use slash-free weights PATHs: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 and /Users/davec/MCP_Local/turboquant-mlx-work/qwen2.5-14b-instruct-tq4
- Context lengths set to 262144 for 27B and 32768 for 14B
- Adds a turboquant provider block (api, api_key not-needed, discover_models false) plus /tq14 and /tq27 quick_commands invoking tq_switch.sh
- push_tq_cmds.py pushes tq14/tq27 quick_commands to all profiles under /Users/davec/.hermes/profiles except 'default', non-destructively merging and re-parsing each config to verify
- tq_switch.sh located at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh

## Concepts
- TurboQuant MLX
- Hermes profile configuration
- provider wiring
- quick_commands
- ruamel yaml safe edit

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py`

_Importance: 5 · Confidence: 1_
