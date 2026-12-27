---
type: file_edit
title: Add turboquant8 provider to develop config
description: Added a second TurboQuant MLX provider entry alongside turboquant
resource: agentmemory://observation/obs_mt9u8lck_cefb46556908
tags: ["YAML config", "LLM provider configuration", "TurboQuant MLX", "file_edit"]
timestamp: 2026-08-26T08:34:42.833631+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

The develop Hermes profile was updated to register a new turboquant8 provider pointing at the TurboQuant MLX worker on port 8008. This adds an 8B Qwen model option with a 131072-token context length while preserving the existing 27B turboquant provider.

## Facts
- File modified: /Users/davec/.hermes/profiles/develop/config.yaml
- Added provider turboquant8 with api http://127.0.0.1:8008/v1
- default_model set to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Model and provider context_length set to 131072
- Existing turboquant provider remains unchanged
- Patch succeeded and lint status was ok

## Concepts
- YAML config
- LLM provider configuration
- TurboQuant MLX

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
