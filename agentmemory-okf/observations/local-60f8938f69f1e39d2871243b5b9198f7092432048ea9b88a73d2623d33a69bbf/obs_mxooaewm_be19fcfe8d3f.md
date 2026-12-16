---
type: CommandRun
title: Start reveal-in-finder server
description: Running a background process to serve files
resource: agentmemory://observation/obs_mxooaewm_be19fcfe8d3f
tags: ["background process", "file serving", "terminal command", "commandrun"]
timestamp: 2026-12-15T12:23:32.086594+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 3
confidence: 1
---
# Summary

The user initiated a background terminal command to start a file server via reveal-in-finder on port 8765. Because notify_on_complete was not set to true, the process will run silently without alerting the system upon exit.

## Facts
- Command executed: reveal-in-finder --serve --port 8765
- Process started in background with PID 45683
- Session ID: proc_8e6fc128916c
- The process is running silently without completion notification

## Concepts
- background process
- file serving
- terminal command

_Importance: 3 · Confidence: 1_
