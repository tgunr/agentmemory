---
type: CommandRun
title: Verified Hermes profile configs for stale keys and model defaults
description: Python script executed via execute_code tool
resource: agentmemory://observation/obs_mt9z89ax_3a1a51e4119d
tags: ["Hermes profile configuration", "YAML config validation", "model provider configuration", "commandrun"]
timestamp: 2026-08-26T10:54:25.302505+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script scanned Hermes profile YAML configs for stale or leading-slash model keys and found none. It then printed the model.provider and model.default values for the develop, ollama, and default profiles, confirming turboquant is configured for develop and ollama while default has no model set.

## Facts
- Searched /Users/davec/.hermes/profiles/*/config.yaml for stale keys /tq08, tq08-stop, /tq14, /tq27; found NONE
- develop profile: model.provider=turboquant, model.default=/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- ollama profile: model.provider=turboquant, model.default=/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- default profile: model.provider=None, model.default=None
- Script exit code 0, stdout captured 297 bytes, duration 10.75 seconds

## Concepts
- Hermes profile configuration
- YAML config validation
- model provider configuration

## Files
- `/Users/davec/.hermes/profiles/*/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
