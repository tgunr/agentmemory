---
type: CommandRun
title: Created llama.cpp reverse proxy on pve.local
description: SSH command wrote /tmp/llama_proxy.py and printed its contents
resource: agentmemory://observation/obs_mtk5u8jh_a47c25ac3735
tags: ["FastAPI reverse proxy", "llama.cpp server", "httpx client", "OpenAI-compatible chat API", "commandrun"]
timestamp: 2026-09-02T13:57:10.201251+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A terminal command used SSH to create /tmp/llama_proxy.py on pve.local, a minimal FastAPI reverse proxy that forwards /v1/chat/completions to a local llama.cpp server. The file was then printed to verify contents. This sets up an OpenAI-compatible API endpoint on port 9091 for the local LLM backend.

## Facts
- Command executed via ssh pve.local with a heredoc writing /tmp/llama_proxy.py
- File is a FastAPI reverse proxy for llama.cpp server at http://127.0.0.1:8080
- Proxy listens on 127.0.0.1:9091 with 600s timeout
- Endpoints: GET /health and POST /v1/chat/completions (OpenAI-compatible)
- Uses httpx.Client and uvicorn; forwards headers except Host
- Exit code 0, no error; file contents echoed back successfully

## Concepts
- FastAPI reverse proxy
- llama.cpp server
- httpx client
- OpenAI-compatible chat API

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
