---
type: CommandRun
title: Listed Hermes log directories to inspect recent log files
description: Terminal command executed with exit code 0
resource: agentmemory://observation/obs_mxyk5dam_33946c36a294
tags: ["log file inspection", "directory listing", "Hermes logging", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T10:25:20.014418+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list and inspect log files in /home/davec/.hermes/logs/ and /home/davec/.hermes/kanban/logs/. The command succeeded, revealing active log files with significant sizes (agent.log, gateway.log, mcp-stderr.log) and a kanban directory with small task-specific logs, useful for debugging or monitoring system state.

## Facts
- Command: ls -lat /home/davec/.hermes/logs/ 2>&1 | head -20; echo ---; ls -lat /home/davec/.hermes/kanban/logs/ 2>&1 | head -10
- Exit code: 0, duration: 509ms, status: ok, no error
- Main logs dir contains agent.log (2.4MB), dashboard-auth.log (1MB), gateway.log (2.5MB), errors.log (866KB), tui_gateway_crash.log (343KB), mcp-stderr.log (15MB)
- Kanban logs dir contains small task log files (~608-616 bytes each) dated Dec 19-20
- Files owned by user davec, most recent activity around Dec 22 04:25

## Concepts
- log file inspection
- directory listing
- Hermes logging
- terminal command execution

## Files
- `/home/davec/.hermes/logs/`
- `/home/davec/.hermes/kanban/logs/`

_Importance: 3 · Confidence: 1_
