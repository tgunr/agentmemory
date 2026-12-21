---
type: CommandRun
title: Inspect Hermes turboquant provider config via Python YAML script
description: Read global and develop profile YAML configs
resource: agentmemory://observation/obs_mt79x5qx_c7c56b0f2061
tags: ["YAML configuration parsing", "LLM provider configuration", "Hermes AI config", "turboquant", "commandrun"]
timestamp: 2026-08-24T13:30:24.707064+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

A Python one-liner was executed to dump turboquant provider settings from Hermes global and develop-profile YAML configs. Both configs point to the same local API endpoint at port 8083 and list Qwen models with context lengths, including a local MLX quantized model. This reveals the LLM provider configuration used by the agent.

## Facts
- Executed python3 heredoc (PID 94777, shell /bin/zsh) to parse two YAML files
- Global config: /Users/davec/.hermes/config.yaml
- Profile config: /Users/davec/.hermes/profiles/develop/config.yaml
- turboquant api endpoint for both: http://127.0.0.1:8083/v1
- Global models: Qwen/Qwen2.5-Coder-14B context 32768, Qwen/Qwen3.8-27B context 262144, /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 context 262144
- Develop profile models: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 context 262144

## Concepts
- YAML configuration parsing
- LLM provider configuration
- Hermes AI config
- turboquant

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
