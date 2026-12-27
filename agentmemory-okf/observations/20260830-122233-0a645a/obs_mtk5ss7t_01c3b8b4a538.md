---
type: CommandRun
title: Llama proxy started on pve.local via SSH
description: Remote execution of /tmp/llama_proxy.py on port 9091
resource: agentmemory://observation/obs_mtk5ss7t_01c3b8b4a538
tags: ["nohup background process", "uvicorn", "HTTP health check", "SSH remote execution", "commandrun"]
timestamp: 2026-09-02T13:56:02.389789+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A terminal command SSHed into pve.local to launch a llama proxy Python script in the background using nohup and uvicorn. The server successfully started listening on 127.0.0.1:9091 and responded to a health check with HTTP 200, confirming the proxy is operational despite a minor disown shell warning.

## Facts
- SSH connected to pve.local and activated ~/.hermes/hermes-agent/venv/bin/activate
- Started /tmp/llama_proxy.py with nohup, logging to /tmp/llama_proxy.log
- Python process PID 2430888 listening on 127.0.0.1:9091 via uvicorn
- Health check curl returned {"status":"ok","llama":404} with HTTP 200 OK
- disown emitted "job not found" warning but process remained running

## Concepts
- nohup background process
- uvicorn
- HTTP health check
- SSH remote execution

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
