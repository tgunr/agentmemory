---
type: CommandRun
title: Check cua-driver daemon process state
description: Verified running PIDs for permissions grant and serve daemon
resource: agentmemory://observation/obs_mt7hhh9x_231b066bf4b7
tags: ["process monitoring", "daemon state", "cua-driver", "macOS app bundle", "commandrun"]
timestamp: 2026-08-24T17:02:10.099417+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

Ran a process status command to inspect three tracked PIDs and confirm the cua-driver daemon state. Output shows the permissions grant chain and the active serve daemon running from the CuaDriver macOS app bundle with internal gate flags engaged and screen recording missing. A new zsh process (PID 98077) was spawned to execute the check.

## Facts
- PID 96574: /bin/zsh -l -c running cua-driver permissions grant, elapsed 02:57
- PID 96685: /Users/davec/.local/bin/cua-driver permissions grant, elapsed 02:56
- PID 96687: /Applications/CuaDriver.app/Contents/MacOS/cua-driver serve --cua-internal-gate-engaged --cua-internal-gate-missing-screen-recording, elapsed 02:56, state R
- Daemon confirmed via ps aux: user davec, 0.0% CPU, 0.1% memory, running since 11:59AM
- New shell process started with PID 98077 (/bin/zsh)

## Concepts
- process monitoring
- daemon state
- cua-driver
- macOS app bundle

## Files
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`
- `/Users/davec/.local/bin/cua-driver`

_Importance: 3 · Confidence: 1_
