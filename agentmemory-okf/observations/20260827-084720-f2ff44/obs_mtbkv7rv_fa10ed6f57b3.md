---
type: CommandRun
title: Listening ports and hermes LaunchAgents plist files
description: Terminal command checked TCP listeners and ~/Library/LaunchAgents
resource: agentmemory://observation/obs_mtbkv7rv_fa10ed6f57b3
tags: ["listening TCP ports", "LaunchAgents", "plist", "hermes gateway", "macOS launchd", "commandrun"]
timestamp: 2026-08-27T13:47:54.519835+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

A terminal command enumerated listening TCP ports matching python/hermes/tui and listed hermes-related LaunchAgents plist files. Several Python processes are listening on ports 5001, 8787, 22222, 8000, and 53509, and multiple hermes gateway/webui plist files exist in ~/Library/LaunchAgents/, indicating local hermes services are running via launchd.

## Facts
- python3.1 PID 1285 listening on TCP 127.0.0.1:5001
- python3.1 PID 1292 listening on TCP *:8787
- Python PID 1295 listening on TCP 127.0.0.1:22222
- python3.1 PID 16636 listening on TCP 127.0.0.1:8000
- python3.1 PID 50694 listening on TCP 127.0.0.1:53509
- LaunchAgents contains ai.hermes.gateway-ollama.plist (Aug 19), ai.hermes.gateway.plist (Aug 22), ai.hermes.webui-watchdog.plist (Jun 17), ai.hermes.webui.plist (Jul 7), com.davec.hermes.gitautocommit.plist (Jul 15)

## Concepts
- listening TCP ports
- LaunchAgents
- plist
- hermes gateway
- macOS launchd

## Files
- `~/Library/LaunchAgents/`

_Importance: 4 · Confidence: 1_
