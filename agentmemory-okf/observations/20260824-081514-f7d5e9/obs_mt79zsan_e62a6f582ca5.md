---
type: CommandRun
title: Scan Hermes configs for turboquant provider entries
description: Killed old process and inspected Qwen3.8-27B model configs across profiles
resource: agentmemory://observation/obs_mt79zsan_e62a6f582ca5
tags: ["Hermes config", "turboquant provider", "Qwen3.8-27B", "MLX model", "commandrun"]
timestamp: 2026-08-24T13:32:27.112035+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

A shell command was executed to terminate an existing process and scan all Hermes AI profile configurations for turboquant provider definitions. The scan found Qwen3.8-27B model configurations with 262144 context length in both the root config and the develop profile, where the develop profile points to a locally hosted MLX turboquant model. This matters for understanding which model endpoints are active across different Hermes profiles.

## Facts
- Shell command started with PID 95625 via /bin/zsh
- Killed PID 94888 and pkill -f 'curl.*chat/completions' processes
- Scanned /Users/davec/.hermes/config.yaml and /Users/davec/.hermes/profiles/*/config.yaml for 'turboquant:' provider
- Root config /Users/davec/.hermes/config.yaml has Qwen/Qwen3.8-27B with context_length: 262144
- Develop profile /Users/davec/.hermes/profiles/develop/config.yaml has local MLX path /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 with context_length: 262144
- Default and ollama profile configs showed no matching turboquant entries

## Concepts
- Hermes config
- turboquant provider
- Qwen3.8-27B
- MLX model

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
