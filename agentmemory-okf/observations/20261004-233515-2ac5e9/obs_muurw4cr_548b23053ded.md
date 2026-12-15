---
type: CommandRun
title: Functional Smoke Test: AgentMemory Observer
description: Verifying designer profile plugin functionality and API connectivity
resource: agentmemory://observation/obs_muurw4cr_548b23053ded
tags: ["smoke test", "plugin architecture", "API integration", "agentmemory_observer", "commandrun"]
timestamp: 2026-10-05T04:51:53.736415+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 6
confidence: 1
---
# Summary

Executed a comprehensive smoke test of the agentmemory_observer plugin within the designer profile. The test verified environment variable resolution, database connectivity, session title lookups, and end-to-end API write capabilities for observations.

## Facts
- The _HERMES_PROFILE variable is used for cosmetic profile-name derivation.
- SECRET is successfully resolved from .env fallback (length 64).
- HERMES_STATE_DB exists at /Users/davec/.hermes/profiles/designer/state.db (size ~7MB).
- API_URL is http://127.0.0.1:3111.
- Live observation test passed: observation count increased from 0 to 1.
- Session cleanup (session/end) returned HTTP 200.
- No 401 Unauthorized errors detected in debug logs.

## Concepts
- smoke test
- plugin architecture
- API integration
- agentmemory_observer

## Files
- `~/.hermes/profiles/designer/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 6 · Confidence: 1_
