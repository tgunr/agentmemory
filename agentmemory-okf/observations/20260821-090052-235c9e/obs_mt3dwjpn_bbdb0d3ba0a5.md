---
type: CommandRun
title: Probed local JSON-RPC gateway on port 63630
description: Python script tested JSON-RPC POST at multiple paths
resource: agentmemory://observation/obs_mt3dwjpn_bbdb0d3ba0a5
tags: ["JSON-RPC", "HTTP 401 Unauthorized", "API gateway probing", "local service discovery", "commandrun"]
timestamp: 2026-08-21T20:10:49.929132+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A Python script probed a local service on port 63630 using JSON-RPC over HTTP POST at four paths. Only /api/v1 accepted the POST method but returned 401 Unauthorized, indicating authentication is required; other paths rejected POST with 405 Method Not Allowed. This confirms a JSON-RPC gateway exists locally but is protected by auth.

## Facts
- Service listening on 127.0.0.1:63630
- POST /api/v1 returns HTTP 401 Unauthorized
- POST /api, /jsonrpc, and / return HTTP 405 Method Not Allowed
- JSON-RPC 2.0 tools.list method was used for probing

## Concepts
- JSON-RPC
- HTTP 401 Unauthorized
- API gateway probing
- local service discovery

_Importance: 5 · Confidence: 1_
