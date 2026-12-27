---
type: CommandRun
title: Inspect Hermes desktop and local server processes
description: macOS host Mini running the Hermes desktop app with a local profile server
resource: agentmemory://observation/obs_mun4pqgu_7f15a7e6dd7d
tags: ["Hermes agent", "macOS desktop app", "local HTTP server", "ephemeral port", "fswatch filesystem monitoring", "commandrun"]
timestamp: 2026-09-29T20:28:41.401469+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 2
confidence: 1
---
# Summary

The terminal check confirmed a macOS Hermes desktop installation is running with a local server bound to 127.0.0.1 on an ephemeral port. This establishes the local runtime layout for the active Hermes session, though the gateway PID and launchd state remain unverified due to truncated output.

## Facts
- Hostname is Mini.local and LocalHostName is Mini.
- Processes are running as user davec under /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app.
- Hermes app PID 15074, renderer helper PID 15207, and GPU helper PID 15080 are active.
- A Python process PID 15579 is running hermes with --profile default serve --host 127.0.0.1 --port 0, indicating a dynamically assigned local port.
- An fswatch process PID 19489 is running with exclusions for .git, node_modules, logs, and database/WAL/SHM files.
- The output was truncated before the contents of ~/.hermes/gateway.pid and the launchctl hermes job listing could be confirmed.

## Concepts
- Hermes agent
- macOS desktop app
- local HTTP server
- ephemeral port
- fswatch filesystem monitoring

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/gateway.pid`

_Importance: 2 · Confidence: 1_
