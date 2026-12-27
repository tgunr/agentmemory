---
type: CommandRun
title: Kill attempt on PID 71209; port 8000 still held by python3.1 PID 88060
description: post_tool_call terminal hook output
resource: agentmemory://observation/obs_mtbdhqzx_7754c679ecb7
tags: ["process termination", "port 8000 still listening", "ps and lsof process inspection", "commandrun"]
timestamp: 2026-08-27T10:21:28.938367+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

Attempted to locate and kill a turboquant_mlx.serve process by PID 71209, but the process was already absent (kill failed with exit code 1). Despite PID 71209 being gone, port 8000 remains occupied by a different python3.1 process (PID 88060) listening on localhost, so the port is not free.

## Facts
- ps -eo pid,args filtered for turboquant_mlx.serve returned no PIDs
- kill 71209 returned exit code 1 (process did not exist or could not be signaled)
- Post-kill check confirmed 71209 gone
- lsof shows TCP 127.0.0.1:8000 still LISTENING
- Listening process is python3.1 PID 88060, user davec, fd 7u

## Concepts
- process termination
- port 8000 still listening
- ps and lsof process inspection

_Importance: 4 · Confidence: 1_
