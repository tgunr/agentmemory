---
type: Search
title: Search for 'Exclusive maintenance refused' error pattern
description: Investigating ownership conflict errors in the codebase
resource: agentmemory://observation/obs_mxly3rg5_30acc7889524
tags: ["HTTP 409 Conflict", "ownership conflict", "gateway runtime ownership", "Exclusive maintenance refused", "search"]
timestamp: 2026-12-13T14:34:59.381525+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

The search identified where the "Exclusive maintenance refused" error is raised and handled. It is primarily linked to gateway runtime ownership conflicts where a profile is already owned by a gateway instance.

## Facts
- Found 8 occurrences of the error string "Exclusive maintenance refused".
- The error is associated with HTTP 409 Conflict status.
- The error message typically suggests: "Drain and stop the gateway, then retry."
- Occurrences span gateway runtime, CLI tests, desktop apps, and documentation.

## Concepts
- HTTP 409 Conflict
- ownership conflict
- gateway runtime ownership
- Exclusive maintenance refused

## Files
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_owner_backfill_live_owner.py`
- `/Users/davec/.hermes/hermes-agent/gateway/runtime_ownership.py`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/features/web-dashboard.md`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_web_server_session_owner_forward.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_session_mutation_standalone.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/gateway-rpc.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/legacy-session-owner-backfill.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/gateway-rpc.test.ts`

_Importance: 5 · Confidence: 1_
