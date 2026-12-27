---
type: CommandRun
title: Inspected buildSendRequest function in hermes-client.js
description: Terminal command extracted 700 chars from Hermes.popclipext/lib/hermes-client.js
resource: agentmemory://observation/obs_mxucu4j5_1e288350fee1
tags: ["HTTP request builder", "API client", "Bearer token authentication", "Idempotency-Key header", "Hermès client JavaScript", "commandrun"]
timestamp: 2026-12-19T11:49:33.425894+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

An agent inspected the Hermes PopClip extension's client library by extracting the buildSendRequest function source. This reveals how the extension authenticates API calls (Bearer token), sets idempotency keys, optionally tags requests with a session key, and POSTs input text to the /v1/runs endpoint. Understanding this request shape is important for any integration or debugging work against the Hermes API.

## Facts
- Command ran in /home/davec/.hermes/kanban/workspaces/t_910c8483 via python3 reading Hermes.popclipext/lib/hermes-client.js
- Function buildSendRequest(endpoint, text, options) builds an HTTP POST request to ${endpoint}/v1/runs
- Headers include Content-Type: application/json, Authorization: Bearer ${token}, Idempotency-Key, and optional X-Hermes-Session-Key from settings.conversation
- Request body is { input: text }; a redactedSummary helper exists for debug logging without token or body text
- Command completed successfully with exit_code 0 and no error

## Concepts
- HTTP request builder
- API client
- Bearer token authentication
- Idempotency-Key header
- Hermès client JavaScript

## Files
- `Hermes.popclipext/lib/hermes-client.js`

_Importance: 4 · Confidence: 1_
