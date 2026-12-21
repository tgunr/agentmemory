---
type: file_edit
title: Updated Hermes profile endpoints to port 8000
description: Patch to /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py changed both local model port references.
resource: agentmemory://observation/obs_mt92p0bf_f0b83ae5bd7f
tags: ["Hermes profiles", "TurboQuant MLX", "wire_profiles.py", "local model server ports", "file_edit"]
timestamp: 2026-08-25T19:43:39.479076+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

A configuration patch updated both Hermes wire profiles to point at the local TurboQuant serve on port 8000 instead of 8083 and 8080. This consolidates the two profiles onto one port and was applied cleanly to wire_profiles.py.

## Facts
- Patch replaced the develop profile target from Qwen3.8-27B TQ4 on :8083 to :8000.
- Patch replaced the ollama profile target from Qwen2.5-14B-Instruct TQ4 (fastest measured) on :8080 to :8000.
- File path is /Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py.
- Patch succeeded and lint status was ok with no output.

## Concepts
- Hermes profiles
- TurboQuant MLX
- wire_profiles.py
- local model server ports

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 4 · Confidence: 1_
