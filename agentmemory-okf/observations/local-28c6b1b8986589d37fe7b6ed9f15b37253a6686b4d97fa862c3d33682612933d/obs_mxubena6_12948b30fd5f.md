---
type: CommandRun
title: Inspected Hermes API capability and skills handlers
description: grep for _handle_capabilities in gateway api_server.py
resource: agentmemory://observation/obs_mxubena6_12948b30fd5f
tags: ["Hermes API server", "capability discovery", "API feature flags", "skills enumeration", "aiohttp web JSON responses", "commandrun"]
timestamp: 2026-12-19T11:09:31.614918+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 2
confidence: 1
---
# Summary

Inspected the Hermes gateway API server implementation to understand capability discovery and skills listing. The /v1/capabilities endpoint advertises runtime and feature flags dynamically, while /v1/skills returns a deterministic installed-skills JSON list. This matters for external UIs and clients probing API support.

## Facts
- _handle_capabilities is an async method at line 2300 in /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py and handles GET /v1/capabilities.
- It builds features with chat_completions, chat_completions_streaming, responses_api, responses_streaming, and run_submission set to True; runs_idempotency comes from _api_runs._idempotency_capabilities(self, store_type=RunIdempotencyStore); it merges _STATIC_FEATURE_FLAGS; run_unknown_resolution is true when runner.session_authority exists; and cors is bool(self._cors_origins).
- The response JSON uses object hermes.api_server.capabilities, platform hermes-agent, model self._model_name, auth type bearer with required bool(self._api_key), runtime mode server_agent with tool_execution server and split_runtime False, and endpoints derived from _CAPABILITY_ENDPOINTS filtered by feature flags.
- _handle_skills begins at line 2328 and handles GET /v1/skills, returning a deterministic JSON listing of installed skills with name, description, and category, the same set shown by /skills list; it uses tools.skills_tool.find_all_skills(skip_disabled=False) and sort_skills, returning a 500 server_error on failure.
- The next handler, _handle_toolsets, begins at line 2339.

## Concepts
- Hermes API server
- capability discovery
- API feature flags
- skills enumeration
- aiohttp web JSON responses

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 2 · Confidence: 1_
