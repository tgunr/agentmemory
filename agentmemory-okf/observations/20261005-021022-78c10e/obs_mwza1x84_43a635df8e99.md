---
type: CommandRun
title: Port 5002 already in use, server fails to bind
description: POST /api/images request returns Internal Server Error; stderr shows bind error on 127.0.0.1:5002
resource: agentmemory://observation/obs_mwza1x84_43a635df8e99
tags: ["port binding conflict", "address already in use", "localhost HTTP server", "errno 48", "commandrun"]
timestamp: 2026-11-27T17:50:46.900006+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A diagnostic curl to a local API on port 5002 returned an Internal Server Error. The server's stderr log reveals the root cause: the server could not bind to 0.0.0.0:5002 because the address is already in use, indicating a port conflict with another running process. This matters because any service expecting to serve on port 5002 will fail until the conflicting process is freed or the port is changed.

## Facts
- Terminal command ran: sleep 3; curl to http://127.0.0.1:5002/api/images?path=/Users/davec/Desktop/DXF/Samples; then tail /tmp/server_stderr.log
- curl output: Internal Server Error
- stderr: ERROR: [Errno 48] error while attempting to bind on address ('0.0.0.0', 5002): [errno 48] address already in use
- Tool status: ok, exit_code: 0, duration_ms: 3350, task_id: 20261005_021022_78c10e
- Another process is already listening on port 5002, preventing the target server from starting

## Concepts
- port binding conflict
- address already in use
- localhost HTTP server
- errno 48

## Files
- `/tmp/server_stderr.log`
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 5 · Confidence: 1_
