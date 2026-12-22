---
type: file_edit
title: Change turboquant API port from 8083 to 8000 in Hermes develop config
description: /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt9267vb_1fc5f142f89c
tags: ["Hermes profile configuration", "API endpoint port change", "YAML config patch", "file_edit"]
timestamp: 2026-08-25T19:29:02.805023+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

The patch tool updated the turboquant API endpoint in the Hermes develop profile configuration, changing the port from 8083 to 8000. The edit succeeded with no lint errors, redirecting local API calls to the new port for the turboquant service.

## Facts
- Old API URL: http://127.0.0.1:8083/v1
- New API URL: http://127.0.0.1:8000/v1
- Modified section: turboquant
- Patch mode: replace; lint status: ok
- Default model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64

## Concepts
- Hermes profile configuration
- API endpoint port change
- YAML config patch

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
