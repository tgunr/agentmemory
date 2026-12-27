---
type: CommandRun
title: Disk usage and cache directory sizes
description: Checked root filesystem capacity and sizes of Hugging Face and turboquant project directories
resource: agentmemory://observation/obs_mt9xlicb_72c9513978a1
tags: ["disk usage", "df -h", "du -sh", "Hugging Face cache", "turboquant MLX project directories", "commandrun"]
timestamp: 2026-08-26T10:08:44.312623+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

A disk-space diagnostic showed the root volume has ample free space, while three project/cache directories account for substantial usage. The sizes are useful for assessing storage pressure for local ML model and build caches.

## Facts
- Root filesystem /dev/disk3s1s1 is 1.8Ti total, 12Gi used, 103Gi available, 11% capacity.
- Hugging Face cache at /Users/davec/.cache/huggingface/hub is 8.5G.
- Directory /Users/davec/MCP_Local/turboquant-mlx-work is 18G.
- Directory /Users/davec/MCP_Local/turboquant-mlx is 16G.
- Command completed with exit code 0 and no error output.

## Concepts
- disk usage
- df -h
- du -sh
- Hugging Face cache
- turboquant MLX project directories

## Files
- `/Users/davec/.cache/huggingface/hub`
- `/Users/davec/MCP_Local/turboquant-mlx-work`
- `/Users/davec/MCP_Local/turboquant-mlx`

_Importance: 2 · Confidence: 1_
