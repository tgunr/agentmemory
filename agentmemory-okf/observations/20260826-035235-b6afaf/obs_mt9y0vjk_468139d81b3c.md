---
type: CommandRun
title: ModuleNotFoundError importing hermes_cli.model_switch
description: Verifying list_provider_models for turboquant provider
resource: agentmemory://observation/obs_mt9y0vjk_468139d81b3c
tags: ["Python module import", "virtual environment", "ModuleNotFoundError", "provider model listing", "commandrun"]
timestamp: 2026-08-26T10:20:41.262165+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

The agent tried to verify how list_provider_models resolves models for the turboquant provider by importing hermes_cli.model_switch, but the module was not found in the virtual environment, indicating the hermes_cli package may not be installed or the import path is incorrect.

## Facts
- Command attempted to import list_provider_models from hermes_cli.model_switch using venv python at /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Error: ModuleNotFoundError: No module named 'hermes_cli'
- Workdir was /Users/davec; exit code was 0 (shell succeeded, Python import failed)
- Target provider was turboquant, expected to query /v1/models endpoint

## Concepts
- Python module import
- virtual environment
- ModuleNotFoundError
- provider model listing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 4 · Confidence: 1_
