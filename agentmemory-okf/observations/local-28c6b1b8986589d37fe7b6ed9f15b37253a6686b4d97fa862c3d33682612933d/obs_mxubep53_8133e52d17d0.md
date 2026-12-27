---
type: Search
title: Located API run endpoints in Hermes gateway platform code
description: Grep of api_server.py and api_server_runs.py for POST /v1/runs route registration
resource: agentmemory://observation/obs_mxubep53_8133e52d17d0
tags: ["HTTP API route registration", "structured run endpoints", "Python API server", "search"]
timestamp: 2026-12-19T11:09:34.023867+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A grep in the Hermes gateway platform directory found where the /v1/runs and /v1/responses HTTP routes are registered. The run endpoint handlers live in api_server_runs.py, while api_server.py contains the route table and concurrency/status helpers.

## Facts
- api_server.py line 65 registers ("responses", ("POST", "/v1/responses")) and ("runs", ("POST", "/v1/runs")) in a routes tuple.
- api_server_runs.py line 325 registers ("POST", "/v1/runs", self._handle_runs) and ("GET", "/v1/runs/{run_id}", self._handle_get_run).
- api_server.py line 1186 resolves max_concurrent_runs with default 10 via APIServerAdapter._resolve_api_server_int.
- api_server.py lines 1242-1243 expose active_runs and stored_runs counts in status output.

## Concepts
- HTTP API route registration
- structured run endpoints
- Python API server

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`
- `~/.hermes/hermes-agent/gateway/platforms/api_server_runs.py`

_Importance: 3 · Confidence: 1_
