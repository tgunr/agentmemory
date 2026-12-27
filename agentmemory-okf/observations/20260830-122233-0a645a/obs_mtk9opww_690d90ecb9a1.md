---
type: CommandRun
title: Restarted llama proxy on pve.local port 9091
description: SSH command killed old process and launched new uvicorn server
resource: agentmemory://observation/obs_mtk9opww_690d90ecb9a1
tags: ["SSH remote command execution", "process management (kill, nohup, disown)", "uvicorn ASGI server", "port 9091 proxy", "Python virtualenv activation", "commandrun"]
timestamp: 2026-09-02T15:44:51.245926+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local killed an old proxy process occupying port 9091, confirmed the port was free, then launched a new llama proxy server using Python/uvicorn in an activated virtualenv. The new process (PID 2680815) is now listening on 127.0.0.1:9091 with successful startup logs.

## Facts
- Killed old process 2430888 via SIGKILL on pve.local
- Port 9091 confirmed FREE after killing old process
- Activated venv at ~/.hermes/hermes-agent/venv/bin/activate
- Started /tmp/llama_proxy.py with nohup, disowned, output to /tmp/llama_proxy.log
- New server PID 2680815 listening on 127.0.0.1:9091 (uvicorn)
- Uvicorn startup logged: server process started, application startup complete
- disown warning: job not found (process already detached by nohup)

## Concepts
- SSH remote command execution
- process management (kill, nohup, disown)
- uvicorn ASGI server
- port 9091 proxy
- Python virtualenv activation

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
