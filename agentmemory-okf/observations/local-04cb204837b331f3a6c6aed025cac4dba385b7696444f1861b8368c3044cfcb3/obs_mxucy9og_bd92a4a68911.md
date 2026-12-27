---
type: CommandRun
title: Grep for route override functions in Hermes API server files
description: Searched for _request_agent_overrides and _select_request_route definitions
resource: agentmemory://observation/obs_mxucy9og_bd92a4a68911
tags: ["API server routing", "agent overrides", "Hermes gateway", "Python code search", "commandrun"]
timestamp: 2026-12-19T11:52:46.720692+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

A terminal grep searched two Hermes gateway API server files for agent override and request routing function definitions. _request_agent_overrides was not found in api_server.py, while _select_request_route was located at line 788 in api_server_openai_routes.py, where it resolves route aliases, per-request overrides, and conflict errors before returning a route tuple.

## Facts
- Command ran in /tmp with exit code 0, searching two Hermes gateway Python files
- _request_agent_overrides was not found in /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py (empty output before separator)
- _select_request_route found at line 788 in api_server_openai_routes.py
- _select_request_route resolves model_routes alias + per-request overrides into (route, agent_overrides, error_response_or_None)
- It imports _error_response and _request_agent_overrides from gateway.platforms.api_server
- It calls self._resolve_route(model_alias), _request_agent_overrides(body, ...), and self._request_route_conflict_error(...)

## Concepts
- API server routing
- agent overrides
- Hermes gateway
- Python code search

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_openai_routes.py`

_Importance: 4 · Confidence: 1_
