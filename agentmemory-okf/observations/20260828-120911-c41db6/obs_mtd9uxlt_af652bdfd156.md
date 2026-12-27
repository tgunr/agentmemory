---
type: CommandRun
title: Listed running Hermes macOS app binaries
description: Inspected active processes to identify a fresh Hermes desktop instance
resource: agentmemory://observation/obs_mtd9uxlt_af652bdfd156
tags: ["macOS process inspection", "ps command", "grep filtering", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-28T18:15:17.917311+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

The terminal check enumerated Hermes application binaries currently running and found one active desktop instance on macOS arm64. This establishes a fresh running process for subsequent capture or inspection.

## Facts
- Command used ps -ax -o pid,lstart,command filtered with grep -E "MacOS/Hermes$" and grep -v grep.
- One Hermes app binary was running: PID 41865, started Fri Aug 28 13:14:31 2026.
- Binary path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Command exited with code 0 and reported no error.

## Concepts
- macOS process inspection
- ps command
- grep filtering
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 2 · Confidence: 1_
