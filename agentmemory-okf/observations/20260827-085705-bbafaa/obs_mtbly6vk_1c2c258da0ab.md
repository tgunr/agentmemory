---
type: CommandRun
title: Inspect serve.py load_turboquant usage and kill wedged TQ serve process
description: Found load_turboquant references in serve.py; killed PID 16636
resource: agentmemory://observation/obs_mtbly6vk_1c2c258da0ab
tags: ["TurboQuant", "mlx-lm", "process management", "model loading", "commandrun"]
timestamp: 2026-08-27T14:18:12.941728+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

Inspected serve.py for load_turboquant integration points and terminated the wedged TurboQuant serve process (PID 16636). The serve script imports and calls load_turboquant from turboquant_mlx.generate with fast=True, indicating TurboQuant-specific model loading path distinct from mlx-lm.

## Facts
- serve.py references load_turboquant at lines 5, 385, 396, 444
- Line 396 imports load_turboquant from turboquant_mlx.generate
- Line 444 calls load_turboquant(model_path, lazy=lazy, fast=True)
- Process 16636 (wedged TQ serve) was successfully killed
- Process 16636 confirmed gone after kill

## Concepts
- TurboQuant
- mlx-lm
- process management
- model loading

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/serve.py`

_Importance: 4 · Confidence: 1_
