---
type: FileRead
title: Status dashboard routes module read
description: hermes_cli/web_routers/status.py
resource: agentmemory://observation/obs_mtydzn2k_3aaf3967f44b
tags: ["FastAPI APIRouter", "late-bound dependencies", "status dashboard endpoints", "gateway health probes", "fileread"]
timestamp: 2026-09-12T12:54:05.699622+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Read the status dashboard routes module containing FastAPI route definitions for health, /api/status, system stats, curator, learning graph, portal, and diagnostics. The module relies heavily on late-bound imports to avoid circular dependencies and support testing with monkeypatches.

## Facts
- File defines FastAPI router `router` and separate `logs_router` mounted by web_server to preserve route-table position.
- Uses late-bound dependencies via `hermes_cli.web_deps.LateState` and `late()` for cycle-safe, monkeypatch-friendly access to app state, config, gateway health, sessions, and lifecycle helpers.
- Imports gateway status helpers: derive_gateway_busy, derive_gateway_drainable, normalize_updated_at, parse_active_agents, resolve_gateway_liveness.
- Defines constants _STATUS_ACTIVE_SESSIONS_TIMEOUT=0.75, _GATEWAY_HEALTH_ROUTE_TIMEOUT=1.0, _HEALTHY_PLATFORM_STATES={connected, running, ok}.
- Includes _safe_call() helper and _count_status_active_sessions() which opens read-only state.db via shared stale-schema heal to avoid routine writes.

## Concepts
- FastAPI APIRouter
- late-bound dependencies
- status dashboard endpoints
- gateway health probes

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/status.py`

_Importance: 4 · Confidence: 1_
