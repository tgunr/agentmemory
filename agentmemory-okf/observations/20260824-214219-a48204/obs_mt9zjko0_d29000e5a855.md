---
type: Observation
title: Memory updated: Hermes LLM model config and live ports
description: Replaced outdated Qwen2.5-Coder-14B and port mappings with verified Qwen3 live state
resource: agentmemory://observation/obs_mt9zjko0_d29000e5a855
tags: ["Qwen3 model configuration", "TurboQuant MLX serving", "LLM port mapping and provider config", "YaRN context extension", "Metal deadlock fix", "observation"]
timestamp: 2026-08-26T11:03:13.245211+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 5
confidence: 1
---
# Summary

Memory entry was replaced to correct outdated model assignments and port mappings. The old text referenced Qwen2.5-Coder-14B with 32K cap and dead :8000 ports; the new text reflects verified live state as of 2026-08-26 with Qwen3 models running on :8080, :8083, and :8008, plus kv-bits removed to fix a Metal deadlock.

## Facts
- /tq14 now uses Qwen/Qwen3-14B-TQ4 (128K native, YaRN 4.0, Apache 2.0) live on :8080 via tq_switch.sh 14
- /tq27 uses Qwen3.8-27B-tq4-g/64 (256K true window, context_length 262144) on :8083 via LaunchAgent com.turboquant.serve
- /tq08 uses Qwen/Qwen3-8B TQ4 standalone on :8008
- kv-bits removed from 14B to fix Metal deadlock in TurboQuantKVCache
- Provider api: ports in config must match live ports or /model shows unreachable
- Slash commands /tg14 /tg27 /reset only appear if registered in quick_commands
- Config files: profiles/ollama/config.yaml + global

## Concepts
- Qwen3 model configuration
- TurboQuant MLX serving
- LLM port mapping and provider config
- YaRN context extension
- Metal deadlock fix

## Files
- `profiles/ollama/config.yaml`
- `tq_switch.sh`

_Importance: 5 · Confidence: 1_
