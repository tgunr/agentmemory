---
type: CommandRun
title: Inspected Authorization header logic in Hermes client
description: Ran grep/sed/node against Hermes.popclipext/lib/hermes-client.js in workspace t_910c8483
resource: agentmemory://observation/obs_mxueeg1g_48bcb745a0c7
tags: ["HTTP Authorization Bearer header", "API client request building", "Idempotency-Key header", "commandrun"]
timestamp: 2026-12-19T12:33:21.076330+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to inspect how the Hermes client builds the Authorization header. Confirmed line 128 uses a Bearer token derived from settings.apiKey, line 181 tracks header presence, and a direct call to buildSendRequest produced a POST request with the Bearer auth and an Idempotency-Key header.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
- Line 128 constructs the Authorization header: `Authorization: \`Bearer ${toText(settings.apiKey)}\`,\``
- Line 181 checks whether request.headers.Authorization is present to set auth state to "set" or "missing"
- Hex dump of line 128 confirms the Bearer token template and trailing comma
- Invoking buildSendRequest("http://x", "hi", {apiKey:"SECRET"}, {}) returned a POST to http://x/v1/runs with headers Content-Type: application/json, Authorization: Bearer SECRET, Idempotency-Key: {} and body { input: "hi" }
- Command exit code was 0 with no error; duration 384 ms

## Concepts
- HTTP Authorization Bearer header
- API client request building
- Idempotency-Key header

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 5 · Confidence: 1_
