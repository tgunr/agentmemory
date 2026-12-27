---
type: CommandRun
title: Created llama.cpp reverse proxy on pve.local
description: SSH command wrote /tmp/llama_proxy.py and verified contents
resource: agentmemory://observation/obs_mtk5rk1e_aac1fc6d8898
tags: ["reverse proxy", "FastAPI", "llama.cpp", "StreamingResponse", "httpx", "uvicorn", "commandrun"]
timestamp: 2026-09-02T13:55:05.131810+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A minimal FastAPI reverse proxy for llama.cpp was deployed to pve.local at /tmp/llama_proxy.py. It proxies chat completions with streaming and health checks to the local llama.cpp server on port 8080, exposing the proxy on port 9091. The file was written via SSH and its contents were printed back to confirm successful creation.

## Facts
- Wrote /tmp/llama_proxy.py on host pve.local via SSH heredoc
- Proxy listens on 127.0.0.1:9091 and forwards to llama.cpp at http://127.0.0.1:8080
- Endpoints: GET /health, POST /v1/chat/completions with streaming via httpx
- Built with FastAPI, httpx.Client (timeout 600s), uvicorn
- Command exit code 0, file contents verified by printing back

## Concepts
- reverse proxy
- FastAPI
- llama.cpp
- StreamingResponse
- httpx
- uvicorn

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
