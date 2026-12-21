---
type: CommandRun
title: Disk prompt cache configuration discovered in serve.py
description: grep for cache flags and listing of ~/.cache directories
resource: agentmemory://observation/obs_mupw6pwj_420e72ae5dc4
tags: ["disk prompt cache", "prompt-prefix cache checkpointing", "MLX serving", "serve.py configuration", "commandrun"]
timestamp: 2026-10-01T18:53:15.808269+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A terminal command was run to locate disk prompt cache configuration in the turboquant-mlx serve.py server and inspect user cache directories. The search confirmed that --disk-cache enables persistent prompt-prefix checkpointing with LRU eviction governed by budget, min-tokens, and save-frequency defaults, and that _extract_disk_cache_args handles flag parsing. No dedicated turboquant/mlx cache directory currently exists under ~/.cache.

## Facts
- Command searched /Users/davec/MCP_Local/turboquant-mlx/serve.py for disk.cache, disk_cache, prompt_cache_dir, cache_dir references
- serve.py lines 70, 78-89, 92, 142, 265, 599-602 reference --disk-cache and related flags
- --disk-cache [DIR] persists prompt-prefix cache checkpoints to disk; evicted states restore from disk
- --disk-cache-budget-gb default is 10 GB with least-recently-used eviction
- --disk-cache-min-tokens default is 512, skipping checkpointing of short prompts
- --disk-cache-save-every default is 1024, throttling checkpoint frequency for growing prompts
- Function _extract_disk_cache_args(argv) defined at serve.py:599 parses disk cache arguments
- ~/.cache exists with multiple subdirectories but no turboquant or mlx-specific cache directories found
- huggingface cache is symlinked to /Volumes/AI/cache/huggingface

## Concepts
- disk prompt cache
- prompt-prefix cache checkpointing
- MLX serving
- serve.py configuration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/serve.py`

_Importance: 5 · Confidence: 1_
