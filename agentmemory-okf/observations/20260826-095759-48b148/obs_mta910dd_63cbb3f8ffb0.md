---
type: file_edit
title: Modified tq_switch.sh stop mode to leave Ollama running
description: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
resource: agentmemory://observation/obs_mta910dd_63cbb3f8ffb0
tags: ["shell script", "process teardown", "Ollama", "TurboQuant", "file_edit"]
timestamp: 2026-08-26T15:28:43.293200+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

The stop mode of tq_switch.sh was edited so that stopping TurboQuant unloads only the TurboQuant model from RAM while leaving Ollama running. Previously it also tore down Ollama and verified port 11434 was closed. This keeps Ollama available for other use when switching back to cloud model.

## Facts
- Removed tear_down_ollama call from the stop case
- Removed lsof check for ollama listening on port 11434
- Updated success message to "TurboQuant model unloaded from RAM — Hermes back on cloud (Ollama left running)"
- stop now only tears down the TurboQuant serve, leaving Ollama running

## Concepts
- shell script
- process teardown
- Ollama
- TurboQuant

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
