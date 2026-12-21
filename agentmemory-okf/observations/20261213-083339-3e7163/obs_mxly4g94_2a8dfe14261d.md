---
type: CommandRun
title: Diagnose Hermes gateway lock, stale PID, and running processes
description: Inspected ~/.hermes/gateway.lock, missing gateway.pid, dead PID 32207, and Hermes process tree
resource: agentmemory://observation/obs_mxly4g94_2a8dfe14261d
tags: ["Hermes gateway process management", "gateway.lock metadata", "stale PID detection", "lsof file handle inspection", "process supervisor", "MCP server child processes", "commandrun"]
timestamp: 2026-12-13T14:35:31.528186+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 5
confidence: 1
---
# Summary

The agent investigated Hermes gateway state by reading the lock file, checking the PID file, using lsof, and listing running Hermes-related processes. The lock references PID 89641, which is alive along with its MCP/supervisor children, while the previously suspected PID 32207 is gone and gateway.pid is empty. The lack of an lsof handle on gateway.lock suggests the lock is metadata-based rather than held open; this helps determine whether the gateway is healthy or stale before restarting or cleaning up.

## Facts
- ~/.hermes/gateway.lock contains JSON with pid 89641, kind "hermes-gateway", start_time 179717230776, hermes_home /Users/davec/.hermes, and argv for hermes_cli/main.py serve --isolated --host 127.0.0.1 --port 0 with an SSH session token file and owner nonce.
- ~/.hermes/gateway.pid is empty or missing.
- lsof on ~/.hermes/gateway.lock returned no output, indicating no process currently holds the file open.
- PID 32207 is no longer running ("32207 gone").
- Process 89641 is alive (~3m44s elapsed) as a Hermes Python process, with child processes including node comfyui-mcp (PID 90515) and process_supervisor.sh (PID 90516) supervising PID 89496.
- Other relevant running processes: redis-server on 127.0.0.1:6379 (PID 29871) and an SSH reverse tunnel to davec@pve.local (PID 2583).

## Concepts
- Hermes gateway process management
- gateway.lock metadata
- stale PID detection
- lsof file handle inspection
- process supervisor
- MCP server child processes

## Files
- `~/.hermes/gateway.lock`
- `~/.hermes/gateway.pid`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh`

_Importance: 5 · Confidence: 1_
