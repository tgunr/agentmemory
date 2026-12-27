---
type: CommandRun
title: Remote proxy config inspection via SSH
description: Checked /tmp/llama_proxy.py and running processes on pve.local
resource: agentmemory://observation/obs_mtk5oxov_76d5fafd6e27
tags: ["proxy configuration", "uvicorn", "httpx AsyncClient", "SSH remote execution", "process checking", "commandrun"]
timestamp: 2026-09-02T13:53:02.859274+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local inspected the Llama proxy configuration in /tmp/llama_proxy.py and checked for a running proxy process. The proxy is configured to serve on port 9091 and forward requests to LLAMA_BASE at 127.0.0.1:8080 via httpx and uvicorn, but no llama_proxy process appears to be currently active.

## Facts
- SSH command executed on pve.local with 10s timeout, exit code 0
- /tmp/llama_proxy.py line 11: LLAMA_BASE = "http://127.0.0.1:8080"
- /tmp/llama_proxy.py line 12: PROXY_PORT = 9091
- Line 21 uses httpx.AsyncClient with base_url=LLAMA_BASE and QUEUE_TIMEOUT
- Line 78 starts uvicorn on host 127.0.0.1 port PROXY_PORT
- pgrep for "llama_proxy" returned only the SSH/zsh command itself; no dedicated proxy process running

## Concepts
- proxy configuration
- uvicorn
- httpx AsyncClient
- SSH remote execution
- process checking

## Files
- `/tmp/llama_proxy.py`

_Importance: 5 · Confidence: 1_
