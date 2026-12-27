---
type: CommandRun
title: Hermes process and system state inspection
description: Terminal check of Hermes processes, app.asar mtime, and PID 38149 status
resource: agentmemory://observation/obs_mtd90j2c_9193df3b46a2
tags: ["process inspection", "Hermes desktop app", "remote debugging port", "process liveness check", "commandrun"]
timestamp: 2026-08-28T17:51:39.393196+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A diagnostic command was run to inspect running Hermes processes, check the app.asar file modification time, and verify whether process 38149 is still alive. The output confirms multiple Hermes processes launched around 12:46, the asar was modified at 12:43, and process 38149 is dead. An active SSH connection to a remote host at 192.168.88.7 was also observed.

## Facts
- Hermes app process (PID 72281) running with --remote-debugging-port=9333, started Fri Aug 28 12:46:09 2026
- Parent shell processes PIDs 72029 and 72031 also started at 12:46:09 2026 launching Hermes
- SSH process PID 53532 connected to davec@192.168.88.7 started at 12:51:38 2026
- app.asar modification time: Aug 28 12:43:24 2026, size 8824431 bytes
- Process 38149 (proc_04063a2f083c) is dead / not found
- Hermes app path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app

## Concepts
- process inspection
- Hermes desktop app
- remote debugging port
- process liveness check

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 4 · Confidence: 1_
