---
type: CommandRun
title: Scanned Hermes profiles for turboquant configuration
description: execute_code inspected config.yaml under /Users/davec/.hermes/profiles
resource: agentmemory://observation/obs_mt9yk08w_f10d6807d8d9
tags: ["Hermes profiles config.yaml", "turboquant MLX model configuration", "YAML profile scanning", "commandrun"]
timestamp: 2026-08-26T10:35:33.821261+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script enumerated Hermes profile directories and parsed each config.yaml to report the model provider/default, turboquant model presence, and turboquant-related quick commands. The scan reveals turboquant MLX models (including qwen3-8b-tq4) are configured only in default, develop, and ollama profiles, while other profiles lack the turboquant provider despite having tq quick_commands defined.

## Facts
- 9 profiles found: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- turboquant provider present in: default, develop, ollama
- turboquant absent in: ai, cc, personal, ranch, shop, systems
- qwen3-8b-tq4 (8B) present in: default, develop, ollama
- All profiles expose tq14/tq27 quick_commands; default/develop/ollama additionally have tq08/tq08-stop
- ollama tq quick_commands include a leading-slash variant '/tq08'

## Concepts
- Hermes profiles config.yaml
- turboquant MLX model configuration
- YAML profile scanning

## Files
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
