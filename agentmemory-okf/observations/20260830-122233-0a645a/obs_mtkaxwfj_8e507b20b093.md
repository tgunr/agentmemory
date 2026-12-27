---
type: CommandRun
title: Restarted llama proxy on pve.local port 9091
description: SSH command killed old process, launched /tmp/llama_proxy.py via nohup, verified listening but health check failed
resource: agentmemory://observation/obs_mtkaxwfj_8e507b20b093
tags: ["SSH remote execution", "process management", "port 9091", "uvicorn", "health check", "commandrun"]
timestamp: 2026-09-02T16:19:59.212251+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local restarted the llama proxy service on port 9091. The old process was killed, the port was confirmed free, and a new uvicorn/python process (pid 2767216) successfully started and began listening. However, the /health endpoint check failed, indicating the service may not be fully operational despite the server process running.

## Facts
- SSH target: pve.local
- Killed process 2683907, confirmed port 9091 was FREE before restart
- Started nohup python /tmp/llama_proxy.py; python pid 2767216 listening on 127.0.0.1:9091 (uvicorn)
- disown warning: job not found for pid 2767216 (non-fatal)
- Server logs show uvicorn startup complete on http://127.0.0.1:9091
- curl -s --max-time 5 http://127.0.0.1:9091/health returned health failed
- Exit code: 0

## Concepts
- SSH remote execution
- process management
- port 9091
- uvicorn
- health check

## Files
- `/tmp/llama_proxy.py`
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
