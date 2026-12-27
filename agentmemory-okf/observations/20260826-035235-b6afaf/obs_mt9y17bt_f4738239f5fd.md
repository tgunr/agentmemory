---
type: CommandRun
title: turboquant provider returns zero models
description: Ran list_provider_models('turboquant') via hermes_cli.model_switch
resource: agentmemory://observation/obs_mt9y17bt_f4738239f5fd
tags: ["model provider listing", "hermes_cli", "turboquant", "ML model registry", "commandrun"]
timestamp: 2026-08-26T10:20:56.534932+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A Python one-liner queried the turboquant model provider through hermes_cli.model_switch.list_provider_models. The command succeeded but returned an empty model list, indicating no models are currently registered or available for this provider.

## Facts
- Command executed from /Users/davec/.hermes/hermes-agent using /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Called hermes_cli.model_switch.list_provider_models('turboquant')
- Result: turboquant provider has 0 models; empty list returned
- Exit code 0, no error output

## Concepts
- model provider listing
- hermes_cli
- turboquant
- ML model registry

## Files
- `/Users/davec/.hermes/hermes-agent`
- `hermes_cli/model_switch`

_Importance: 3 · Confidence: 1_
