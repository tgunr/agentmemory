---
type: FileRead
title: Read ImgTagPlus CLI entry point implementation
description: Inspected cli.py for daemon startup and server lifecycle logic.
resource: agentmemory://observation/obs_mupvntoa_82b98af55d24
tags: ["Python CLI entry point", "subprocess daemon", "PID file management", "health endpoint polling", "psutil process validation", "fileread"]
timestamp: 2026-10-01T18:38:34.229671+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 2
confidence: 1
---
# Summary

The read reveals the CLI's server lifecycle management for ImgTagPlus, including detached daemon startup, PID persistence, and health-check polling. This matters for understanding how the CLI starts, identifies, and later stops the Web UI server process.

## Facts
- The file is the CLI entry point for interactive manager and headless tagging mode.
- It defines a PID file at tempfile.gettempdir()/imgtagplus_server_<uid or default>.pid.
- It checks whether a recorded server PID is running and whether that process command line includes imgtagplus and server.py before signaling it.
- start_server_daemon launches server.py with subprocess.Popen in a new session, sets PYTHONPATH to the parent directory, and writes the child PID to the PID file.
- Startup polls http://127.0.0.1:5000/health up to 20 times with 0.25-second delays and reports success only on HTTP 200.

## Concepts
- Python CLI entry point
- subprocess daemon
- PID file management
- health endpoint polling
- psutil process validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
