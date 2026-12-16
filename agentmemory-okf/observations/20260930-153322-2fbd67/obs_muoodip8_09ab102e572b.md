---
type: FileRead
title: Read CLI implementation
description: Examining the interactive menu and server management logic in cli.py
resource: agentmemory://observation/obs_muoodip8_09ab102e572b
tags: ["CLI menu", "daemon management", "sandbox vs full file access", "headless task execution", "fileread"]
timestamp: 2026-09-30T22:26:49.962154+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

The user read a portion of the CLI entry point to understand how the background server is managed and how the user interacts with the application via a terminal menu. This reveals the distinction between sandbox and full file access modes.

## Facts
- The CLI provides a menu to start/stop/restart a background server daemon.
- Two server modes exist: Sandbox Access (ffsa=False) and Full File Access (ffsa=True).
- `restart_server_daemon` bounces the server by calling stop and then start with preserved config.
- Option [5] allows running a headless tagging task by specifying a directory path.
- The interactive menu displays the current Web UI status, URL (http://127.0.0.1:5000), and active mode.

## Concepts
- CLI menu
- daemon management
- sandbox vs full file access
- headless task execution

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 3 · Confidence: 1_
