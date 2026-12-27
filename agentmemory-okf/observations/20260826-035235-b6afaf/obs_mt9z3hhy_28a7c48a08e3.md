---
type: CommandRun
title: Hermes profile config inspection across 10 profiles
description: Python script scanned /Users/davec/.hermes/profiles config.yaml files for quick_commands and turboquant models
resource: agentmemory://observation/obs_mt9z3hhy_28a7c48a08e3
tags: ["Hermes profiles", "YAML configuration inspection", "quick_commands", "turboquant MLX models", "active_provider", "commandrun"]
timestamp: 2026-08-26T10:50:42.643628+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A Python script inspected Hermes profile YAML configs to inventory quick_commands and turboquant model assignments. The develop and ollama profiles use turboquant as active provider, while others use kilocode, nous, or none. Only default, develop, and ollama define turboquant models; ollama's config has an irregular '/tq08' quick-command key.

## Facts
- Scanned 10 profile directories: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- active_provider: nous (ai, shop), kilocode (cc, personal, ranch, systems), None (default), turboquant (develop, ollama)
- tq quick_cmds tq14/tq27 present in all profiles; tq08 and tq08-stop only in default, develop, ollama; ollama has an irregular '/tq08' key with leading slash
- tq commands invoke bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh with args 8, 14, 27, or stop
- turboquant provider models only present in default, develop, ollama; models include qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, qwen3-8b-tq4

## Concepts
- Hermes profiles
- YAML configuration inspection
- quick_commands
- turboquant MLX models
- active_provider

## Files
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/profiles/*/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
