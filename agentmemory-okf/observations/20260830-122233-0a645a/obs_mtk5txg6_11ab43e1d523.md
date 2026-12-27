---
type: CommandRun
title: Created llama.cpp reverse proxy script on pve.local
description: SSH command wrote /tmp/llama_proxy.py and verified its contents
resource: agentmemory://observation/obs_mtk5txg6_11ab43e1d523
tags: ["FastAPI reverse proxy", "llama.cpp", "httpx client", "uvicorn", "commandrun"]
timestamp: 2026-09-02T13:56:55.825786+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A terminal command was run over SSH to pve.local that wrote a minimal FastAPI reverse proxy to /tmp/llama_proxy.py and printed its contents to confirm successful creation. The proxy forwards chat completion and health requests to a local llama.cpp server, intended to sit between clients and the model backend on port 9091.

## Facts
- Command executed via SSH to pve.local with a 10-second timeout
- Created /tmp/llama_proxy.py using a heredoc and printed it back to verify
- Script is a FastAPI reverse proxy forwarding to llama.cpp at http://127.0.0.1:8080
- Proxy listens on 127.0.0.1:9091 with a 600-second timeout
- Exposes GET /health and POST /v1/chat/completions endpoints
- Uses httpx.Client for upstream communication and uvicorn for serving
- Exit code was 0 with no errors

## Concepts
- FastAPI reverse proxy
- llama.cpp
- httpx client
- uvicorn

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
