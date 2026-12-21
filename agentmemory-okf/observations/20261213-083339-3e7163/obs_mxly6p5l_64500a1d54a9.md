---
type: FileRead
title: Read web_server_sessions.py offline mutation and gateway forwarding logic
description: Read lines 150-270 of the dashboard session server implementation
resource: agentmemory://observation/obs_mxly6p5l_64500a1d54a9
tags: ["FastAPI HTTPException", "runtime epoch and generation fencing", "offline store mutation", "gateway ownership and control socket forwarding", "HTTP 409 and 503 error handling", "fileread"]
timestamp: 2026-12-13T14:37:16.377268+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 4
confidence: 1
---
# Summary

The read exposed how dashboard mutations choose between an offline shared-writer path and forwarding to a live gateway owner. The logic adds runtime-epoch and revision fencing plus ownership-aware error handling to avoid ambiguous 409 responses when another gateway owns the session store.

## Facts
- The read covered /Users/davec/.hermes/hermes-agent/hermes_cli/web_server_sessions.py from line 150 through the truncated section, including _mutate_offline_store and the start of _mutate_via_gateway_owner.
- _mutate_offline_store is a standalone edit using the process's single shared writer and the owner lock; it opens a read-write session DB and validates import payloads before mutation.
- For imports, it calls db._validate_import_payload on params['payload']['sessions'] and returns HTTP 400 with {'errors': errors} on validation failure.
- It obtains runtime_epoch via a SELECT epoch FROM runtime_epoch WHERE singleton=1, or calls begin_runtime_epoch(db, instance_id='dashboard-offline') if absent.
- It calls mutate_runtime_session with epoch, principal_id=actor.subject, expected_generation, optional _authorize_write, and session_id/request_id/expected_revision/operation/payload parameters.
- _mutate_via_gateway_owner forwards standalone dashboard mutations to the live gateway owner over the control socket because a separately launched dashboard is not the store owner; exclusive offline-maintenance reservation can otherwise lose and writes die with a bare 409 (#138915).
- If the owner reservation loses and discovery is anything other than absent, the edit answers 503 with discovery's reason rather than a bare 409 (#144141).
- Transport failures after endpoint discovery are treated as not owner-less and surface as retryable 503, including slow first dials or owner restarts between discovery and mint; only the owner's refusal frame is handled separately.

## Concepts
- FastAPI HTTPException
- runtime epoch and generation fencing
- offline store mutation
- gateway ownership and control socket forwarding
- HTTP 409 and 503 error handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_sessions.py`

_Importance: 4 · Confidence: 1_
