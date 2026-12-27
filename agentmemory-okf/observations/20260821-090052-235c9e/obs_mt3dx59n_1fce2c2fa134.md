---
type: CommandRun
title: Python diagnostic script fails with HTTP 404 on Hermes config endpoint
description: Attempted to query http://127.0.0.1:63630/hermes/config for auth token
resource: agentmemory://observation/obs_mt3dx59n_1fce2c2fa134
tags: ["HTTP 404", "JSON-RPC", "local API inspection", "Hermes service", "commandrun"]
timestamp: 2026-08-21T20:11:17.862148+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A Python diagnostic script tried to retrieve an authentication token from a local Hermes service at http://127.0.0.1:63630/hermes/config, then use it to call JSON-RPC tools.list. The initial GET request returned HTTP 404, causing an unhandled urllib.error.HTTPError and preventing the fallback POST attempts. This indicates the Hermes service may not be running on that port or uses a different endpoint path.

## Facts
- Python 3.9 script ran via terminal to fetch config from local Hermes service on port 63630
- GET http://127.0.0.1:63630/hermes/config returned HTTP Error 404: Not Found
- Script aborted before reaching POST attempts to /api/v1 and / with JSON-RPC tools.list method
- Exit code was 0 despite Python traceback; no token or secrets were captured

## Concepts
- HTTP 404
- JSON-RPC
- local API inspection
- Hermes service

## Files
- `stdin (inline Python script)`

_Importance: 3 · Confidence: 1_
