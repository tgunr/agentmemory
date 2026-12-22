---
type: CommandRun
title: Hermes config endpoint port changed from 8083 to 8000
description: In-place sed edit of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mt926mze_93165dea73ff
tags: ["Hermes config", "API endpoint port", "turboquant MLX", "in-place config edit", "commandrun"]
timestamp: 2026-08-25T19:29:22.392003+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The terminal command performed an in-place sed edit on the Hermes config file, changing the API endpoint port from 8083 to 8000 across all occurrences. A follow-up grep confirmed turboquant configuration remains intact, including model paths for Qwen3 14B and 27B variants. The edit was auto-approved despite being flagged as a config/env modification.

## Facts
- sed replaced 127.0.0.1:8083/v1 with 127.0.0.1:8000/v1 globally in /Users/davec/.hermes/config.yaml
- grep -n 'turboquant' returned matches at lines 2, 4, 108, 111, 115, 117, 667, 670
- Config references turboquant models: qwen3-14b-tq4 and Qwen3.8-27B-tq4-g64 under /Users/davec/MCP_Local/turboquant-mlx-work/ and /Users/davec/MCP_Local/turboquant-mlx/
- Command was flagged as in-place edit of Hermes config/env and auto-approved by smart approval
- Exit code 0, no error

## Concepts
- Hermes config
- API endpoint port
- turboquant MLX
- in-place config edit

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
