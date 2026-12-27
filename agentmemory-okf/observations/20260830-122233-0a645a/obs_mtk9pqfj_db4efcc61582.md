---
type: CommandRun
title: Created llama.cpp reverse proxy on pve.local
description: SSH command wrote /tmp/llama_proxy.py and verified its contents
resource: agentmemory://observation/obs_mtk9pqfj_db4efcc61582
tags: ["reverse proxy", "FastAPI", "llama.cpp", "httpx", "uvicorn", "OpenAI API proxy", "commandrun"]
timestamp: 2026-09-02T15:45:38.572080+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A terminal command over SSH to pve.local created /tmp/llama_proxy.py, a minimal FastAPI reverse proxy that forwards /v1/chat/completions to a local llama.cpp server on port 8080. The script was verified by printing its contents; the command exited with code 0. This provides an OpenAI-compatible chat completion endpoint on port 9091 with a 10-minute upstream timeout.

## Facts
- Command executed over SSH to pve.local via terminal tool
- Created /tmp/llama_proxy.py, a minimal FastAPI reverse proxy for llama.cpp server
- Proxy listens on 127.0.0.1:9091 and forwards to http://127.0.0.1:8080 (LLAMA_BASE)
- Exposes GET /health and POST /v1/chat/completions endpoints
- Uses httpx.Client with 600s timeout; strips hop-by-hop headers before forwarding
- File contents printed back to verify; exit code 0, no error

## Concepts
- reverse proxy
- FastAPI
- llama.cpp
- httpx
- uvicorn
- OpenAI API proxy

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
