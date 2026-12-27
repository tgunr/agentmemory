---
type: FileRead
title: serve.py model loading section (lines 435-454)
description: _tq_aware_load handles streaming vs turboquant loading and patches module load functions
resource: agentmemory://observation/obs_mtblydxu_0ea9c2623eac
tags: ["model loading", "streaming inference", "TurboQuant", "Metal cache limit", "monkeypatching", "fileread"]
timestamp: 2026-08-27T14:18:22.095720+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Read a slice of serve.py revealing the _tq_aware_load implementation. It dispatches between streaming and TurboQuant model loading paths, optionally applies a Metal cache limit, supports a return_config flag, and monkeypatches _server_mod and _utils_mod load functions to use this aware loader. File is 1024 lines total.

## Facts
- Lines 435-454 of serve.py show _tq_aware_load branching between load_streaming (when streaming) and load_turboquant (otherwise)
- load_streaming returns (model, tokenizer, cache); cache stays alive via StreamingSwitchLinear module references
- load_turboquant is called with lazy=lazy, fast=True for non-streaming path
- cache_limit_mode triggers _apply_metal_cache_limit when set
- return_config flag controls whether cfg is returned alongside model and tokenizer
- _server_mod.load and _utils_mod.load are both reassigned to _tq_aware_load

## Concepts
- model loading
- streaming inference
- TurboQuant
- Metal cache limit
- monkeypatching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/serve.py`

_Importance: 5 · Confidence: 1_
