---
type: CommandRun
title: Inspect llama proxy status on pve.local
description: SSH check of /tmp/llama_proxy.py and ports 9090/9091
resource: agentmemory://observation/obs_mtk4t7db_b167d1d63784
tags: ["reverse proxy", "llama.cpp", "FastAPI", "port occupancy check", "cola de solicitudes", "commandrun"]
timestamp: 2026-09-02T13:28:22.412600+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic SSH command on pve.local to verify the llama proxy configuration and runtime state. The proxy file exists at /tmp/llama_proxy.py and is configured to listen on port 9091 forwarding to llama.cpp on 127.0.0.1:8080 with a concurrency limit of 1, but no proxy process is currently running. Port 9090 remains occupied while 9091 is available.

## Facts
- Ran ssh pve.local to inspect /tmp/llama_proxy.py (first 20 lines), running processes, and port occupancy
- File defines a queue-aware reverse proxy for llama.cpp server using FastAPI
- LLAMA_BASE = http://127.0.0.1:8080, PROXY_PORT = 9091, MAX_CONCURRENT = 1, QUEUE_TIMEOUT = 600
- No llama_proxy process is running; only the ssh/zsh command itself appeared in pgrep
- Port 9090 is LISTEN (occupied); port 9091 is free

## Concepts
- reverse proxy
- llama.cpp
- FastAPI
- port occupancy check
- cola de solicitudes

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
