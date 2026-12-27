---
type: CommandRun
title: Remote llama proxy health check shows service down after shutdown
description: SSH to pve.local, curl /health and tail /tmp/llama_proxy.log
resource: agentmemory://observation/obs_mtk5seq8_eca8e476a141
tags: ["HTTP health check", "Uvicorn", "502 Bad Gateway", "llama proxy", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-09-02T13:55:44.907994+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote diagnostic over SSH to pve.local checked the health of a local llama proxy on port 9091. The curl health check reported "down", while the proxy log showed Uvicorn had started, returned a 502 Bad Gateway for a chat completions request, briefly answered 200 OK to /health, then shut down process 2423317 entirely.

## Facts
- Executed via ssh pve.local with an 8-second sleep before diagnostics
- curl http://127.0.0.1:9091/health returned "down"
- Uvicorn logs show startup on http://127.0.0.1:9091
- POST /v1/chat/completions returned 502 Bad Gateway
- GET /health returned 200 OK
- Server process 2423317 shut down completely
- Log file: /tmp/llama_proxy.log

## Concepts
- HTTP health check
- Uvicorn
- 502 Bad Gateway
- llama proxy
- SSH remote diagnostics

## Files
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
