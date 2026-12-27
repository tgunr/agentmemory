---
type: file_edit
title: Increase quick-command subprocess timeout and add error handling
description: tui_gateway/methods_tools.py quick command dispatch
resource: agentmemory://observation/obs_mtfaxszw_f3362b19563f
tags: ["subprocess timeout handling", "quick command dispatch", "error handling", "Ollama cold load", "file_edit"]
timestamp: 2026-08-30T04:21:03.847555+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 6
confidence: 1
---
# Summary

The quick command dispatch previously called subprocess.run with a 30s timeout and no exception handling, so a slow child (e.g. cold Ollama model load) or spawn failure crashed the handler and surfaced as a bare "internal error". The patch raises the cap to 120s and converts both TimeoutExpired and generic exceptions into structured _err responses with diagnostic codes 4019/4020.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- subprocess.run timeout raised from 30s to 120s
- Wrapped subprocess.run in try/except for subprocess.TimeoutExpired returning _err with code 4019 and diagnostic about local model (Ollama) cold load
- Added generic Exception handler returning _err with code 4020 and failure details
- Purpose: prevent bare "internal error" surfacing to desktop on slow/failed quick commands

## Concepts
- subprocess timeout handling
- quick command dispatch
- error handling
- Ollama cold load

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
