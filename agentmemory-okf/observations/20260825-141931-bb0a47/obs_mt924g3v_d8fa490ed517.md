---
type: FileRead
title: Read wire_profiles.py: Hermes-to-TurboQuant config wiring script
description: Python script that patches two Hermes profile configs with TurboQuant MLX provider settings
resource: agentmemory://observation/obs_mt924g3v_d8fa490ed517
tags: ["ruamel.yaml safe editing", "Hermes profile config layering", "TurboQuant MLX quantization", "OpenAI-compatible base_url provider block", "quick_commands model switching", "fileread"]
timestamp: 2026-08-25T19:27:40.166322+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The script programmatically wires both Hermes profiles (develop and ollama) to local TurboQuant MLX inference servers, injecting provider and quick_command settings. It matters because it manages local model routing/switching for a coding agent, so changes to it affect how requests are dispatched between the 27B and 14B quantized models.

## Facts
- Script path: /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py (58 lines, 2171 bytes).
- Wires /Users/davec/.hermes/profiles/develop/config.yaml to Qwen3.8-27B-tq4-g64 at http://127.0.0.1:8083/v1 and /Users/davec/.hermes/profiles/ollama/config.yaml to qwen2.5-14b-instruct-tq4 at http://127.0.0.1:8080/v1.
- Uses ruamel.yaml with preserve_quotes=True and CommentedMap to safely edit existing YAML without reordering/comment loss.
- Sets model.default, model.provider="turboquant", model.base_url; adds providers.turboquant with api, api_key="not-needed", default_model, discover_models=False, name, and a models map.
- context_length is 262144 for 27B models and 32768 otherwise (determined by substring "27B" in model id).
- Adds quick_commands tq14 and tq27, each type "exec" running bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14 or 27 to switch models.
- Uses slash-free weights path as the model id to avoid "/-key mangling" documented in hermes-config-layering.

## Concepts
- ruamel.yaml safe editing
- Hermes profile config layering
- TurboQuant MLX quantization
- OpenAI-compatible base_url provider block
- quick_commands model switching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
