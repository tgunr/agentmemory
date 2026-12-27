---
type: CommandRun
title: Started llama proxy server on pve.local
description: SSH command launched /tmp/llama_proxy.py via nohup on remote host
resource: agentmemory://observation/obs_mtk5pdi9_1b6bd130480b
tags: ["Python server deployment", "Uvicorn", "SSH remote execution", "background process", "llama proxy", "commandrun"]
timestamp: 2026-09-02T13:53:23.358916+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background Python server (llama_proxy.py) was launched via SSH on pve.local using nohup and disown. Despite a harmless disown job-not-found error, Uvicorn started successfully and is listening on port 9091 bound to localhost, confirming the proxy is operational.

## Facts
- Executed SSH command on pve.local to start /tmp/llama_proxy.py in background with nohup and disown
- Python process PID 2423317 is listening on 127.0.0.1:9091
- Uvicorn server running on http://127.0.0.1:9091, startup complete
- disown reported "job not found" but the server started successfully (non-fatal)
- Server output redirected to /tmp/llama_proxy.log

## Concepts
- Python server deployment
- Uvicorn
- SSH remote execution
- background process
- llama proxy

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
