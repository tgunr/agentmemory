---
type: CommandRun
title: llama.cpp fails to bind 127.0.0.1:8080 (port already in use)
description: Diagnosing repeated launchd-restart failures of com.davec.llamacpp
resource: agentmemory://observation/obs_msakmu93_5f84248e105b
tags: ["llama.cpp server", "launchd job management", "port binding conflict", "lsof socket inspection", "HTTP server socket bind failure", "commandrun"]
timestamp: 2026-08-01T16:13:55.225877+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 6
confidence: 1
---
# Summary

The llama.cpp server crashes repeatedly because port 8080 on 127.0.0.1 is already occupied by an existing llama process (PID 13957), and launchd keeps restarting it into a bind-failure loop. The out log is empty while the error log pinpoints the socket bind failure plus CORS-without-API-key warnings. This matters because any client expecting the server on 8080 will fail until the port conflict or launchd configuration is resolved.

## Facts
- lsof shows PID 13957 (process name llama, user davec) holding TCP 127.0.0.1:8080 in LISTEN state
- launchctl list shows job com.davec.llamacpp present (label PID field 1)
- /tmp/llamacpp.err.log shows repeated "start: couldn't bind HTTP server socket, hostname: 127.0.0.1, port: 8080" followed by "exiting due to HTTP server error" and "cleaning up before exit..."
- Warnings in log: CORS set to allow all origins ('*') with no API key set, flagged as a cross-origin security risk, with reference to llama.cpp PR #25655
- /tmp/llamacpp.out.log is empty
- Log timestamps indicate repeated failed startup cycles roughly 0.112s apart in the tail

## Concepts
- llama.cpp server
- launchd job management
- port binding conflict
- lsof socket inspection
- HTTP server socket bind failure

## Files
- `/tmp/llamacpp.err.log`
- `/tmp/llamacpp.out.log`

_Importance: 6 · Confidence: 1_
