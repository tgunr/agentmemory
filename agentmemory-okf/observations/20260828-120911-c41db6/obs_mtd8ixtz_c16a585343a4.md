---
type: CommandRun
title: Attempted to launch Electron app with logging (rejected)
description: Terminal command backgrounded with & instead of background=true
resource: agentmemory://observation/obs_mtd8ixtz_c16a585343a4
tags: ["Electron logging", "terminal backgrounding constraint", "commandrun"]
timestamp: 2026-08-28T17:37:58.723409+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

A command was attempted to quit the running Hermes desktop Electron app and relaunch it with electron logging enabled, capturing output to /tmp/hb-electron.log. The terminal tool rejected it because the process was backgrounded with & rather than the required background=true parameter. No process was launched and no log was produced.

## Facts
- Command tried to kill a running Hermes Electron process, then launch the macOS arm64 binary with ELECTRON_ENABLE_LOGGING=1, redirecting output to /tmp/hb-electron.log
- Command used trailing & to background the process, which the terminal tool rejects
- Exit code -1 with error instructing to use background=true parameter instead
- Target binary: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes

## Concepts
- Electron logging
- terminal backgrounding constraint

## Files
- `/tmp/hb-electron.log`

_Importance: 2 · Confidence: 1_
