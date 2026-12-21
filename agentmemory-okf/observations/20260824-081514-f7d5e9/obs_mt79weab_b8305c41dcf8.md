---
type: FileRead
title: Read wire_profiles.py - Hermes profile wiring script
description: /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py
resource: agentmemory://observation/obs_mt79weab_b8305c41dcf8
tags: ["ruamel.yaml safe YAML editing", "Hermes profile configuration", "TurboQuant MLX local serving", "YAML quick_commands", "fileread"]
timestamp: 2026-08-24T13:29:49.060849+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

Read the contents of wire_profiles.py, which configures two local Hermes profiles to point at TurboQuant MLX serving endpoints. The script sets model defaults, base URLs, provider blocks, and non-destructive quick-command switches for both profiles using ruamel.yaml to preserve YAML formatting.

## Facts
- Script wires two Hermes profiles using ruamel.yaml for safe in-place edits that preserve quotes and comments.
- develop profile (/Users/davec/.hermes/profiles/develop/config.yaml) maps to Qwen3.8-27B TQ4 on http://127.0.0.1:8083/v1.
- ollama profile (/Users/davec/.hermes/profiles/ollama/config.yaml) maps to Qwen2.5-14B-Instruct TQ4 on http://127.0.0.1:8080/v1.
- Model IDs use slash-free filesystem paths (e.g., /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64) to avoid /-key mangling.
- Adds a turboquant provider block and /tq14 /tq27 quick_commands (exec type) invoking tq_switch.sh 14 or 27 to each profile.
- File contains 58 lines total.

## Concepts
- ruamel.yaml safe YAML editing
- Hermes profile configuration
- TurboQuant MLX local serving
- YAML quick_commands

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 5 · Confidence: 1_
