---
type: CommandRun
title: agentmemory facet stats API returns HTTP 405 Method Not Allowed
description: Python urllib POST to localhost:3111/agentmemory/facets/stats failed
resource: agentmemory://observation/obs_mthm0gzz_862bb5bba61f
tags: ["HTTP 405 Method Not Allowed", "REST API", "agentmemory", "Python urllib", "commandrun"]
timestamp: 2026-08-31T19:06:36.429554+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

A Python script attempted to query the agentmemory facet statistics endpoint via POST but received HTTP 405 Method Not Allowed, indicating the endpoint may not accept POST or the path is incorrect. The script loads an API secret from ~/.agentmemory/.env and targets the local agentmemory server on port 3111.

## Facts
- Python script used urllib to POST JSON to http://localhost:3111/agentmemory/facets/stats with body {"dimension": "grok_bucket"}
- Request authenticated with Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env
- Server responded HTTP Error 405: Method Not Allowed
- Exit code was 0 despite the traceback being printed

## Concepts
- HTTP 405 Method Not Allowed
- REST API
- agentmemory
- Python urllib

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
