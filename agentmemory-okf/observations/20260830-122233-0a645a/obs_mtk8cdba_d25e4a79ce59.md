---
type: CommandRun
title: Health check on pve.local port 9091 proxy
description: SSH diagnostic verifying listener, /health endpoint, and proxy log
resource: agentmemory://observation/obs_mtk8cdba_d25e4a79ce59
tags: ["health check", "port listening", "httpx async/sync error", "proxy log", "commandrun"]
timestamp: 2026-09-02T15:07:15.426577+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Ran an SSH command on pve.local to verify the service on port 9091 is reachable. The port is open and bound to a Python process, the /health endpoint responds 200 OK with status ok, though llama reports 404. An httpx async/sync iterator RuntimeError appeared in the output but did not prevent the health check from succeeding.

## Facts
- Port 9091 is LISTENING on 127.0.0.1 via Python process pid=2430888
- curl to http://127.0.0.1:9091/health returned {"status":"ok","llama":404}
- A RuntimeError occurred in httpx/_models.py: "Attempted to call an async iterator on an sync stream"
- Access log shows GET /health HTTP/1.1 200 OK from 127.0.0.1:37174
- Log tail was requested from /tmp/llama_proxy.log

## Concepts
- health check
- port listening
- httpx async/sync error
- proxy log

## Files
- `/tmp/llama_proxy.log`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/httpx/_models.py`

_Importance: 4 · Confidence: 1_
