---
type: CommandRun
title: List Hermes serve processes and listening TCP ports
description: Diagnostic check of local servers via pgrep and lsof
resource: agentmemory://observation/obs_muwfxj3j_f29e97d4fe5e
tags: ["process inspection with pgrep", "listening port enumeration with lsof", "Hermes CLI serve mode", "local service discovery", "端口占用排查", "commandrun"]
timestamp: 2026-10-06T08:52:36.460072+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The agent ran pgrep to find running "serve --host" processes and lsof to enumerate listening TCP ports. It confirmed a Hermes serve instance (PID 20237, bound loopback on an ephemeral port) plus a separate "fm serve" on 0.0.0.0:8001, and mapped other local services including Ollama, Redis, node on 3113, and several macOS system daemons. This provides a port/service inventory useful for diagnosing port conflicts or connecting to local APIs.

## Facts
- PID 20237: Hermes python 3.14.7 interpreter (from /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3) running '--profile default serve --host 127.0.0.1 --port 0', listening on 127.0.0.1:54906
- PID 27392: '/usr/bin/fm serve --host 0.0.0.0 --port 8001', listening on *:8001
- Hermes launcher script sets HERMES_HOME, inserts /Users/davec/.hermes/hermes-agent into sys.path, and delegates to hermes_cli.main; supports --print-runtime-command and --run-module flags
- Ollama listening on *:11434 (PID 44314) and 127.0.0.1:49628 (PID 43624)
- Redis (redis-ser PID 27370) listening on 127.0.0.1:6379 and [::1]:6379
- Other listeners: node PID 41804 on 127.0.0.1:3113; iii PID 41789 on *:49134, 127.0.0.1:3111, 127.0.0.1:3112; python3.1 PID 27379 on 127.0.0.1:5001; PID 73981 on *:5002; PID 72797 on 127.0.0.1:57588
- macOS system services: ControlCenter on *:5000 and *:7000, rapportd *:52639, mediasharing *:3689, X11.bin *:6000, SetappAgent 127.0.0.1:2432, iMCP *:50335, BetterTouchTool 127.0.0.1:64832/8002, PopClip *:58906, Dropshare 127.0.0.1:34344
- Command exited 0 in 0.17s using one terminal tool call via hermes_tools

## Concepts
- process inspection with pgrep
- listening port enumeration with lsof
- Hermes CLI serve mode
- local service discovery
- 端口占用排查

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
