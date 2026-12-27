---
type: CommandRun
title: Scanned Hermes profiles for turboquant model configs
description: Python script read config.yaml across all Hermes profiles
resource: agentmemory://observation/obs_mt9z4m9p_84ae3cf3c541
tags: ["Hermes profiles", "turboquant", "MLX models", "quick commands", "commandrun"]
timestamp: 2026-08-26T10:51:35.483332+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A Python script iterated over Hermes profile configs in /Users/davec/.hermes/profiles, extracting quick_commands and turboquant provider models. All profiles share the same four tq quick commands, but only default, develop, and ollama configure turboquant models, pointing to local Qwen3 MLX checkpoints (8B, 14B, 27B). This reveals which profiles are set up for turboquant inference.

## Facts
- Scanned 9 profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profiles define quick commands tq-stop, tq08, tq14, tq27
- Turboquant provider models exist only in default, develop, and ollama profiles
- Model paths are local MLX checkpoints: qwen3-8b-tq4, qwen3-14b-tq4, Qwen3.8-27B-tq4-g64 under /Users/davec/MCP_Local/turboquant-mlx*
- ai, cc, personal, ranch, shop, systems profiles have empty turboquant model lists

## Concepts
- Hermes profiles
- turboquant
- MLX models
- quick commands

## Files
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/profiles/*/config.yaml`

_Importance: 4 · Confidence: 1_
