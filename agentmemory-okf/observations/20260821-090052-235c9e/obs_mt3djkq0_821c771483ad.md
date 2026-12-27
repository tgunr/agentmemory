---
type: CommandRun
title: curl POST to local server returned Method Not Allowed
description: POST to http://127.0.0.1:63630/ with command.dispatch payload
resource: agentmemory://observation/obs_mt3djkq0_821c771483ad
tags: ["HTTP Method Not Allowed", "local service endpoint", "command dispatch", "commandrun"]
timestamp: 2026-08-21T20:00:44.708933+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A curl POST to the local service on port 63630 was rejected with "Method Not Allowed", indicating the endpoint does not accept POST (or the path/method combination is wrong). The payload intended to dispatch an "optimize" command for planning an Abacus data-gathering app/skill. The credential in the request should be treated as exposed and rotated.

## Facts
- Command: curl -s -X POST http://127.0.0.1:63630/ with Content-Type application/json
- Request body method: command.dispatch, params.name: optimize
- Request params.arg requested planning an app/skill to pull sessions/data from abacus.ai account davec@mac.com (password redacted)
- Request params.session_id: test_ready_1
- Server response: {"detail":"Method Not Allowed"}
- Exit code: 0 (curl succeeded; HTTP error returned by server)

## Concepts
- HTTP Method Not Allowed
- local service endpoint
- command dispatch

_Importance: 3 · Confidence: 1_
