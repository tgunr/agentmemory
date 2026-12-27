---
type: CommandRun
title: HERMES_API_KEY usage found in methods_tools.py
description: Searched ~/.hermes/hermes-agent for HERMES_API_KEY references
resource: agentmemory://observation/obs_mxyhkkqd_5fec990c234c
tags: ["API key retrieval", "HERMES_API_KEY", "get_secret fallback pattern", "commandrun"]
timestamp: 2026-12-22T09:13:10.645076+00:00
source: agentmemory
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
importance: 5
confidence: 1
---
# Summary

A grep search for HERMES_API_KEY across the hermes-agent directory found exactly one reference in methods_tools.py at line 1262, where the API key is loaded via get_secret with fallback to config. No references exist in documentation, config, or script files.

## Facts
- Single match found: /home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py line 1262: api_key = get_secret("HERMES_API_KEY", "") or cfg.get("api_key", "")
- No matches found in .md, .yaml, .sh, .toml files under ~/.hermes/hermes-agent
- Command executed via execute_code tool, duration 22488ms, exit code 0, status ok
- Kernel session reused, execution count 4, state not reset

## Concepts
- API key retrieval
- HERMES_API_KEY
- get_secret fallback pattern

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
