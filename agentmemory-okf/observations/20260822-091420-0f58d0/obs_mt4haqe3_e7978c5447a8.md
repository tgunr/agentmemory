---
type: CommandRun
title: Gateway discovered on port 55254, config endpoint returned JSON-RPC parse error
description: Port scan of 127.0.0.1 ports 54321-65535 via Python socket script
resource: agentmemory://observation/obs_mt4haqe3_e7978c5447a8
tags: ["port scanning", "JSON-RPC", "gateway service", "HTTP API", "commandrun"]
timestamp: 2026-08-22T14:33:36.792307+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 4
confidence: 1
---
# Summary

A Python socket scan discovered a gateway service on localhost port 55254. Attempting to query its /hermes/config endpoint yielded a JSON-RPC parse error (-32700) with an invalid message format, so the profile and quick_commands configuration could not be retrieved.

## Facts
- Gateway service found listening on 127.0.0.1 port 55254
- GET http://127.0.0.1:55254/hermes/config returned JSON-RPC 2.0 error code -32700
- Error message: Parse error: Invalid JSON: Invalid message format
- Request ID in error response: 0325D725-3ECA-49C2-99BF-B1A02C86BEBD
- quick_commands inspection (optimize, classify, route, action, am) did not complete due to config fetch failure

## Concepts
- port scanning
- JSON-RPC
- gateway service
- HTTP API

_Importance: 4 · Confidence: 1_
