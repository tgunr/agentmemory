---
type: discovery
title: tui_gateway processes and launchctl plists status
description: Terminal process inspection on macOS host
resource: agentmemory://observation/obs_mtbkv6r7_1db4370df6d6
tags: ["process inspection", "launchctl plists", "tui_gateway", "discovery"]
timestamp: 2026-08-27T13:47:53.201004+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Investigated running gateway processes and launch daemon state to understand the current tui_gateway deployment. Multiple entry processes are active across different terminals, plus a slash worker handling a specific session. The ai.hermes.gateway launchd plist is loaded and running under PID 7804.

## Facts
- Four tui_gateway.entry processes running: PIDs 8083, 31753, 4174, 41641, all using /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry
- One tui_gateway.slash_worker process running: PID 25733, session-key 20260826_043818_5826f5, model z-ai/glm-5.2:free
- Launchctl plists found: ai.hermes.webui-watchdog (stopped, -), ai.hermes.webui (PID 1292), com.davec.hermes.gitautocommit (stopped, -), ai.hermes.gateway (PID 7804)
- All processes owned by user davec

## Concepts
- process inspection
- launchctl plists
- tui_gateway

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`

_Importance: 5 · Confidence: 1_
