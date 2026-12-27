---
type: FileRead
title: Wire Hermes profiles to TurboQuant local serves
description: wire_profiles.py uses ruamel to safely edit develop/ollama config.yaml
resource: agentmemory://observation/obs_mta6jw6w_6dc5863bacdf
tags: ["TurboQuant", "Hermes profile wiring", "ruamel yaml safe edit", "hermes-config-layering", "quick_commands", "fileread"]
timestamp: 2026-08-26T14:19:25.494416+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 6
confidence: 1
---
# Summary

Read the wire_profiles.py script that configures both Hermes profiles (develop and ollama) to use local TurboQuant MLX serves on port 8000. It safely edits each profile's config.yaml via ruamel, injecting a turboquant provider block and /tq14 /tq27 quick commands, using the full weights path as the model id to dodge slash-key mangling.

## Facts
- File: /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py
- develop profile -> Qwen3.8-27B TQ4 (ID_27=/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64) on http://127.0.0.1:8000/v1
- ollama profile -> Qwen2.5-14B-Instruct TQ4 (ID_14=/Users/davec/MCP_Local/turboquant-mlx-work/qwen2.5-14b-instruct-tq4) on http://127.0.0.1:8000/v1
- Targets /Users/davec/.hermes/profiles/develop/config.yaml and /Users/davec/.hermes/profiles/ollama/config.yaml
- Sets model.default, model.provider="turboquant", model.base_url; adds providers.turboquant block (api, api_key="not-needed", default_model, discover_models=False, name, models with context_length 262144 for 27B / 32768 for 14B)
- Adds quick_commands tq14/tq27 exec entries calling tq_switch.sh 14/27
- Uses slash-free weights PATH as model id to avoid /-key mangling trap documented in hermes-config-layering
- Uses ruamel.yaml with preserve_quotes=True for safe editing

## Concepts
- TurboQuant
- Hermes profile wiring
- ruamel yaml safe edit
- hermes-config-layering
- quick_commands

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 6 · Confidence: 1_
