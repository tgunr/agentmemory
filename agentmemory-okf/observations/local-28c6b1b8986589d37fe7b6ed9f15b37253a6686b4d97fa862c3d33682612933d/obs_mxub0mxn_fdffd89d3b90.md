---
type: CommandRun
title: Searched body.get() usage patterns in api_server_runs.py
description: grep for body.get( and body[ across the API server runs module
resource: agentmemory://observation/obs_mxub0mxn_fdffd89d3b90
tags: ["API request body parsing", "body.get() pattern", "Flask/FastAPI request handling", "commandrun"]
timestamp: 2026-12-19T10:58:37.979413+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched for body.get() and body[] access patterns in api_server_runs.py to understand how the API server extracts request fields. The search returned 14 matches across multiple handler functions, revealing consistent use of body.get() for extracting parameters like instructions, session_id, model, input, and choice, often with default values or fallback chains. This establishes the primary pattern for request body parsing in this module.

## Facts
- Command ran in ~/.hermes/hermes-agent/gateway/platforms directory targeting api_server_runs.py
- Found body.get() calls at lines: 536 (instructions), 537 (previous_response_id), 539 (conversation_history), 821 (hosted_room_dispatch, _room_execution_policy), 830 (input), 842-844 (previous_response_id, session_id, model), 894 (model with default), 1408 (choice), 1414 (choice with default), 1416 (request_id), 1420 (all, resolve_all), 1498 (input, message, text fallback chain)
- Command completed successfully with exit code 0 and no errors
- Tool call ID: call_abb56faa808f4ba31f6ad1e1, task ID: 6e4e76fb-812b-40d9-81bf-159287c396ea

## Concepts
- API request body parsing
- body.get() pattern
- Flask/FastAPI request handling

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 5 · Confidence: 1_
