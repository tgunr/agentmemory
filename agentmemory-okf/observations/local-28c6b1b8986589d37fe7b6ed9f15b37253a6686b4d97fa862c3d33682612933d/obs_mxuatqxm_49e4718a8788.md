---
type: CommandRun
title: Health endpoint implementation found in api_server.py
description: grep output showing route registrations and async handler methods
resource: agentmemory://observation/obs_mxuatqxm_49e4718a8788
tags: ["health check endpoint", "API route registration", "Bearer authentication", "async web request handler", "commandrun"]
timestamp: 2026-12-19T10:53:16.570997+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A terminal grep command inspected api_server.py to locate health endpoint handling. It found route registrations for /health, /health/detailed, and /v1/health, plus the async handler implementations: a simple unauthenticated health check returning status ok, and an authenticated detailed handler exposing gateway state for dashboard probing.

## Facts
- File: /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py
- Health routes registered at lines 62 and 1520-1522: /health, /health/detailed, /v1/health
- _handle_health at line 2213 returns simple JSON: {"status": "ok", "platform": "hermes-agent", "version": _hermes_version()}
- _handle_health_detailed at line 2218 requires @_require_auth Bearer auth and returns gateway state, platforms, PID for dashboard probing
- Detailed handler imports from gateway.status: derive_gateway_busy, derive_gateway_drainable, normalize_updated_at, parse_active_agents, read_runtime_status
- Command exit code 0, no error

## Concepts
- health check endpoint
- API route registration
- Bearer authentication
- async web request handler

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
