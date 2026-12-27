---
type: CommandRun
title: Wrote llama.cpp queue proxy script to pve.local
description: SSH command deployed /tmp/llama_proxy.py and verified dependencies
resource: agentmemory://observation/obs_mtk4fqpa_4b2fb80664c0
tags: ["FastAPI reverse proxy", "llama.cpp", "asyncio semaphore queueing", "OpenAI-compatible API", "SSE streaming", "Hermes gateway", "commandrun"]
timestamp: 2026-09-02T13:17:54.284195+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An 81-line FastAPI reverse proxy script was written to /tmp/llama_proxy.py on pve.local. It acts as a queue-aware intermediary between the Hermes gateway and llama.cpp, exposing the OpenAI-compatible API on port 9090 with single-worker concurrency via an asyncio.Semaphore. Required packages were verified installed in the project virtualenv.

## Facts
- Wrote 81-line Python script to /tmp/llama_proxy.py on pve.local via heredoc
- FastAPI reverse proxy listening on port 9090, forwarding to llama.cpp at http://127.0.0.1:8080
- MAX_CONCURRENT=1 provides single-worker queueing; QUEUE_TIMEOUT=600 seconds
- Endpoints: /health, /v1/models, /v1/chat/completions with streaming (SSE) and non-streaming support
- fastapi, httpx, uvicorn confirmed installed in ~/.hermes/hermes-agent/venv/bin/python

## Concepts
- FastAPI reverse proxy
- llama.cpp
- asyncio semaphore queueing
- OpenAI-compatible API
- SSE streaming
- Hermes gateway

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
