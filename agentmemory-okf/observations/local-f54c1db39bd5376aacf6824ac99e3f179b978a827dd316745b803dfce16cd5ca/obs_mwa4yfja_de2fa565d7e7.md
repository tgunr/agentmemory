---
type: CommandRun
title: Probe /api/tags on localhost:11500 returns empty models list
description: Health/timing probe of an Ollama-compatible local API server
resource: agentmemory://observation/obs_mwa4yfja_de2fa565d7e7
tags: ["Ollama API", "/api/tags endpoint", "local HTTP service probe", "curl timing (-w)", "API health check", "commandrun"]
timestamp: 2026-11-10T03:33:51.519798+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 3
confidence: 1
---
# Summary

A curl probe against the local service on 127.0.0.1:11500 hit the Ollama-style /api/tags endpoint and got HTTP 200 in under 1ms. The server is reachable and healthy but reports an empty models array, meaning no models are currently registered/loaded, which matters if downstream work expects a model to be present.

## Facts
- Command: curl -s -m 10 http://127.0.0.1:11500/api/tags with a timing format string
- Response body: {"models":[]} — no models available on the server
- HTTP status 200, total time 0.000980s
- Exit code 0, no error

## Concepts
- Ollama API
- /api/tags endpoint
- local HTTP service probe
- curl timing (-w)
- API health check

_Importance: 3 · Confidence: 1_
