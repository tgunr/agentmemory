---
type: FileRead
title: OPERATIONS.md server management and sandbox controls section
description: Documentation for CLI server lifecycle and path access controls
resource: agentmemory://observation/obs_muoogoi3_b4c2d8e2d71c
tags: ["server lifecycle management", "PID file", "health check", "sandbox controls", "environment variables", "fileread"]
timestamp: 2026-09-30T22:29:17.447158+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

Read a portion of the operations documentation describing how the ImgTagPlus server is managed via CLI commands, including detached subprocess launching, PID file handling, health-check-gated startup, and validated shutdown. The sandbox controls section begins but was truncated.

## Facts
- CLI commands: imgtagplus --start-server, --stop-server, --restart-server
- Server launched as detached subprocess of imgtagplus/server.py
- PID file stored in system temp directory, namespaced by user ID where available
- Startup reported successful only when http://127.0.0.1:5000/health returns HTTP 200
- Stop logic validates stored PID resembles an ImgTagPlus server before signaling
- Web UI path access controlled by environment variables (sandbox controls section)

## Concepts
- server lifecycle management
- PID file
- health check
- sandbox controls
- environment variables

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/OPERATIONS.md`

_Importance: 3 · Confidence: 1_
