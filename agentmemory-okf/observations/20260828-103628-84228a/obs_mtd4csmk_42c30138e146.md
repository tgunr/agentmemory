---
type: CommandRun
title: Desktop Hermes process and connections.json inspected on mini.local
description: Running release build binary; connections.json updated after process start
resource: agentmemory://observation/obs_mtd4csmk_42c30138e146
tags: ["Hermes desktop", "macOS process inspection", "inode hardlink", "connections.json", "commandrun"]
timestamp: 2026-08-28T15:41:13.577439+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The running Hermes desktop app is the repository release build rather than a separate installed binary, and the matching inode indicates it is the same file as /Applications/Hermes.app. The connections.json file was modified after the process started, indicating runtime state changes during this session.

## Facts
- Process PID 55790 started Fri Aug 28 10:29:13 2026.
- connections.json mtime is 2026-08-28 10:39:18, after the process start time.
- The running executable is /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes.
- /Applications/Hermes.app/Contents/MacOS/Hermes and the release build executable share inode 695874429 with matching size, mode, and timestamp.
- connections.json is located at /Users/davec/Library/Application Support/Hermes/connections.json.

## Concepts
- Hermes desktop
- macOS process inspection
- inode hardlink
- connections.json

## Files
- `/Users/davec/Library/Application Support/Hermes/connections.json`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
