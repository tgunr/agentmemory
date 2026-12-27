---
type: Search
title: Inspect _handle_get_run implementation in api_server_runs.py
description: Located the GET /v1/runs/{run_id} status handler
resource: agentmemory://observation/obs_mxub6xji_0cb35af12b46
tags: ["run status endpoint", "API server runs", "ownership and permission checks", "search"]
timestamp: 2026-12-19T11:03:31.662034+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The search located the pollable run-status endpoint handler. It delegates ownership and authorization to _load_owned_run, then returns the loaded status as JSON or an error response.

## Facts
- Search ran in /home/davec/.hermes/hermes-agent for _handle_get_run and related run status handlers
- _handle_get_run is defined at line 1287 in gateway/platforms/api_server_runs.py
- It calls _load_owned_run with permission="status" and active_fallback=True
- It returns either the error response or a JSON response containing the run status
- The following handler, _handle_run_events, uses the same status permission and ownership checks

## Concepts
- run status endpoint
- API server runs
- ownership and permission checks

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 3 · Confidence: 1_
