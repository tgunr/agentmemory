---
type: CommandRun
title: Grep router and function definitions in actions.py
description: Listed FastAPI routes and helper functions for gateway restart, migrate, drain, and Hermes update endpoints
resource: agentmemory://observation/obs_mxyf7su3_23b30d3aeb37
tags: ["FastAPI router", "gateway restart endpoint", "web routes", "commandrun"]
timestamp: 2026-12-22T08:07:15.387078+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

A terminal grep command was run to enumerate route decorators and function definitions in the actions web router module, revealing the API surface for gateway lifecycle operations and Hermes update management. This matters because it documents the REST endpoints and internal helpers used to trigger gateway restarts, migrations, drains, and Hermes channel updates.

## Facts
- Command: grep -n "@router\|def \|restart" /home/davec/.hermes/hermes-agent/hermes_cli/web_routers/actions.py | head -60
- Routes found: POST /api/gateway/restart, GET /api/gateway/migrate/plan, POST /api/gateway/migrate, POST /api/gateway/drain, POST /api/hermes/update, POST /api/hermes/update/cancel, GET /api/hermes/update/check, POST /api/hermes/update/channel
- Key functions include restart_gateway, gateway_migrate_plan, gateway_migrate, gateway_drain, update_hermes, cancel_hermes_update, check_hermes_update, set_hermes_update_channel
- Gateway restart endpoint calls _spawn_gateway_restart with interrupt=True and returns pid and name "gateway-restart"
- _action_result falls back to restart_successor_result(log_dir) when name is "gateway-restart"

## Concepts
- FastAPI router
- gateway restart endpoint
- web routes

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_routers/actions.py`

_Importance: 3 · Confidence: 1_
