---
type: CommandRun
title: Patched quick_commands and providers in 9 profile config.yaml files
description: Python script using ruamel.yaml to normalize turboquant model configs
resource: agentmemory://observation/obs_mt9z403w_5ff81b7c32ef
tags: ["YAML configuration migration", "ruamel.yaml", "turboquant provider models", "quick_commands normalization", "commandrun"]
timestamp: 2026-08-26T10:51:06.762380+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script iterated over all profile directories under /Users/davec/.hermes/profiles, loaded each config.yaml with ruamel.yaml, normalized quick_commands to bare tq08/tq14/tq27/tq-stop exec keys, ensured any turboquant provider contained all three quantized Qwen3 models with 131072 context length, and wrote the files back. All 9 profiles were successfully patched.

## Facts
- Patched 9 profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Profile directory: /Users/davec/.hermes/profiles
- Added quick_commands tq08, tq14, tq27, tq-stop exec keys pointing to /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with args 8, 14, 27, stop
- Ensured turboquant providers contain models Qwen3.8-27B-tq4-g64, qwen3-14b-tq4, qwen3-8b-tq4 each with context_length 131072
- Used ruamel.YAML with preserve_quotes=True and indent(mapping=2, sequence=4, offset=2)
- Removed stale/leading-slash tq keys before re-adding normalized bare keys
- Script exit code 0, duration 11.32s

## Concepts
- YAML configuration migration
- ruamel.yaml
- turboquant provider models
- quick_commands normalization

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
