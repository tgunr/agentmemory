---
type: file_edit
title: Update wire profile URLs to port 8000
description: Standardized both model server URLs to localhost:8000/v1
resource: agentmemory://observation/obs_mt926s79_0ae47ea1d4f2
tags: ["wire profiles", "MLX model server endpoint configuration", "port standardization", "URL configuration", "file_edit"]
timestamp: 2026-08-25T19:29:29.155028+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 5
confidence: 1
---
# Summary

A patch unified two wire profile endpoint URLs (URL_27 and URL_14) to point at the same localhost port 8000, replacing previous distinct ports 8083 and 8080. The edit succeeded and passed linting, indicating the model server endpoints are now standardized on a single local port.

## Facts
- File modified: /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py
- URL_27 changed from http://127.0.0.1:8083/v1 to http://127.0.0.1:8000/v1
- URL_14 changed from http://127.0.0.1:8080/v1 to http://127.0.0.1:8000/v1
- Patch applied successfully with lint status ok
- Model ID paths ID_27 and ID_14 were unchanged

## Concepts
- wire profiles
- MLX model server endpoint configuration
- port standardization
- URL configuration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 5 · Confidence: 1_
