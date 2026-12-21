---
type: CommandRun
title: Inspect running CuaDriver processes and permission grant state
description: ps check on lingering cua-driver permission grant and serve processes
resource: agentmemory://observation/obs_mt7hgybz_892954846bd5
tags: ["macOS TCC permissions", "Screen Recording permission", "process inspection with ps", "CuaDriver desktop automation", "codesign verification", "commandrun"]
timestamp: 2026-08-24T17:01:45.548476+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

The agent inspected process state to determine whether the previously launched cua-driver permissions grant command had completed. It found the grant processes still lingering plus an active serve instance explicitly flagged with --cua-internal-gate-missing-screen-recording, indicating Screen Recording permission was not granted. This diagnosis matters because missing macOS TCC permissions block desktop automation.

## Facts
- PID 96574 (/bin/zsh -l -c cua-driver permissions grant | head -40) was still in state S after 02:32 elapsed
- cua-driver serve running as PID 96687 with flags --cua-internal-gate-engaged --cua-internal-gate-missing-screen-recording
- Two cua-driver permissions grant processes active: PID 96685 and PID 96683
- codesign --verify --strict was running on /Applications/CuaDriver.app/Contents/MacOS/cua-driver (PID 97794)
- cua-driver mcp --no-overlay running since 11:55AM (PID 94698)
- Binary paths: /Users/davec/.local/bin/cua-driver (symlink/wrapper) and /Applications/CuaDriver.app/Contents/MacOS/cua-driver

## Concepts
- macOS TCC permissions
- Screen Recording permission
- process inspection with ps
- CuaDriver desktop automation
- codesign verification

## Files
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`
- `/Users/davec/.local/bin/cua-driver`

_Importance: 5 · Confidence: 1_
