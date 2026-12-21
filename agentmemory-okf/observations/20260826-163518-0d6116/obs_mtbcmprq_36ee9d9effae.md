---
type: CommandRun
title: Verified TurboQuant model catalog includes Qwen3 8B
description: Inspected Hermes config providers.turboquant via Python YAML parsing
resource: agentmemory://observation/obs_mtbcmprq_36ee9d9effae
tags: ["TurboQuant", "MLX model catalog", "YAML configuration inspection", "model context length", "commandrun"]
timestamp: 2026-08-27T09:57:21.011403+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 3
confidence: 1
---
# Summary

A Python YAML check inspected the Hermes provider configuration for TurboQuant. It found the 14B model configured as default and confirmed the 8B quantized model is available in the catalog with a 131072 context length. This verifies that the expected 8B model entry exists for subsequent use.

## Facts
- The command loaded /Users/davec/.hermes/config.yaml with yaml.safe_load and read providers.turboquant.
- TurboQuant default_model is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- The models catalog contains /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 with context_length 262144.
- The models catalog contains /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 with context_length 262144.
- The models catalog contains /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with context_length 131072.
- The check confirmed the qwen3-8b-tq4 path is present in the catalog and exited with code 0.

## Concepts
- TurboQuant
- MLX model catalog
- YAML configuration inspection
- model context length

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
