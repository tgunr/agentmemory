---
type: CommandRun
title: Inspect gateway restart, migrate, and drain router code
description: Terminal command read web_routers/actions.py and searched auth references
resource: agentmemory://observation/obs_mxyfdhpz_1dbb78aad14f
tags: ["FastAPI router", "gateway restart", "drain control", "token authentication", "commandrun"]
timestamp: 2026-12-22T08:11:40.919214+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

The command inspected the gateway action router and showed restart, migration, and drain endpoints. The drain endpoint is documented as never unauthenticated on a network bind, with authentication handled by dashboard_auth token routes or local session gates. The displayed output was truncated before showing the grep results.

## Facts
- Read lines 170-260 of /home/davec/.hermes/hermes-agent/hermes_cli/web_routers/actions.py.
- The file defines POST /api/gateway/restart, which spawns a gateway restart with interrupt=True.
- The file defines GET /api/gateway/migrate/plan and POST /api/gateway/migrate for multiplex migration.
- The file defines POST /api/gateway/drain for begin/cancel drain requests via gateway.drain_control markers.
- The drain endpoint documents token-auth, cookie gate, and legacy session-token authentication paths.

## Concepts
- FastAPI router
- gateway restart
- drain control
- token authentication

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_routers/actions.py`

_Importance: 4 · Confidence: 1_
