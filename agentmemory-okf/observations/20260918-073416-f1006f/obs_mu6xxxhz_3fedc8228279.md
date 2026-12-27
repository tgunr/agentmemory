---
type: CommandRun
title: Process check shows agent memory hooks running
description: bash mirror-okf.sh spawning okf-bridge.py export
resource: agentmemory://observation/obs_mu6xxxhz_3fedc8228279
tags: ["process monitoring", "agent memory hooks", "OKF bridge export", "bash/python interop", "commandrun"]
timestamp: 2026-09-18T12:34:47.635726+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the process tree around agent memory hook PID 25845, confirming that mirror-okf.sh is actively running and has spawned okf-bridge.py to perform a JSON export into /Volumes/AI/agentmemory/agentmemory-okf. Several other long-running python services (hermes, mcp servers, uvicorn, webui) are also active on the system.

## Facts
- PID 25845 is bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh, running 01:42:51, parent PID 23940
- PID 25894 is python3 /Volumes/AI/agentmemory-hooks/okf-bridge.py --export /tmp/okf-export-merged-XXXXXX.json --out /Volumes/AI/agentmemory/agentmemory-okf --quiet, child of 25845
- Other active python3 processes include hermes serve, multiple mcp-server-git instances, kernel_runner.py, uvicorn app.main:app, and hermes-webui server.py
- Command executed: date; process tree for PID 25845; grep for python3/curl/git processes

## Concepts
- process monitoring
- agent memory hooks
- OKF bridge export
- bash/python interop

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`
- `/tmp/okf-export-merged-XXXXXX.json`
- `/Volumes/AI/agentmemory/agentmemory-okf`

_Importance: 5 · Confidence: 1_
