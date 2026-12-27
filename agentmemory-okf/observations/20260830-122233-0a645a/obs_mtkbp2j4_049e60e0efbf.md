---
type: CommandRun
title: Restarted llama proxy on pve.local port 9091
description: SSH command to kill old process and start uvicorn server
resource: agentmemory://observation/obs_mtkbp2j4_049e60e0efbf
tags: ["Python uvicorn server", "nohup background process", "SSH remote command execution", "Port 9091 proxy service", "commandrun"]
timestamp: 2026-09-02T16:41:06.828755+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote SSH command to pve.local killed an existing process, activated a Python virtual environment, and launched llama_proxy.py via nohup in the background. The Uvicorn server started successfully and is listening on port 9091, though the /health endpoint check returned failure. A minor disown warning occurred but did not prevent the server from running.

## Facts
- Port 9091 was confirmed free on pve.local before restart
- Python process PID 2824848 is listening on 127.0.0.1:9091
- Uvicorn startup completed successfully per /tmp/llama_proxy.log
- Health check curl to http://127.0.0.1:9091/health failed
- disown emitted "job not found" warning (non-fatal, process still running)
- Command ran via SSH on pve.local with 15 second timeout

## Concepts
- Python uvicorn server
- nohup background process
- SSH remote command execution
- Port 9091 proxy service

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
