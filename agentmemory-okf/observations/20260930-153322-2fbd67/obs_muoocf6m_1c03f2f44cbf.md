---
type: CommandRun
title: Investigate server port and environment configuration
description: Checking process listening on port 5001 and server.py port logic
resource: agentmemory://observation/obs_muoocf6m_1c03f2f44cbf
tags: ["uvicorn", "environment variables", "port binding", "Python server configuration", "commandrun"]
timestamp: 2026-09-30T22:25:58.747104+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

The user investigated why the server is running on port 5001 instead of the default 5000. The output confirms a uvicorn process is active on 5001 and reveals the environment variable logic used for host and port configuration in server.py.

## Facts
- A python3.1 process (PID 6709) is listening on TCP port 5001 (mapped to commplex-link).
- A curl request to http://127.0.0.1:5001/ returned a 404 Not Found from uvicorn.
- In server.py, start_server defaults to port 5000 but accepts a port argument.
- Host configuration uses IMGTAGPLUS_HOST and IMGTAGPLUS_LOOPBACK environment variables.

## Concepts
- uvicorn
- environment variables
- port binding
- Python server configuration

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
