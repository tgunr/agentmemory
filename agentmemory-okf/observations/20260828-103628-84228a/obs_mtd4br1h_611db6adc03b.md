---
type: CommandRun
title: Checked mini.local Hermes desktop version and running processes
description: Diagnostics on mini.local for Hermes.app build metadata and desktop/Electron processes
resource: agentmemory://observation/obs_mtd4br1h_611db6adc03b
tags: ["macOS Info.plist version metadata", "Electron desktop app process inspection", "Hermes desktop app", "Wispr Flow", "commandrun"]
timestamp: 2026-08-28T15:40:24.867151+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

A diagnostic command queried mini.local's Hermes.app version and build metadata, then scanned running Hermes/Electron processes. It found Hermes 0.17.0 with a build timestamp of 2026-08-28 10:28 and confirmed the desktop app is running from a release build path. The truncated output limits confirmation of the desktop-ssh bridge directory.

## Facts
- /Applications/Hermes.app/Contents/Info.plist reports CFBundleShortVersionString and CFBundleVersion both 0.17.0.
- The /Applications/Hermes.app/Contents/MacOS/Hermes binary modification time is 2026-08-28 10:28.
- Process scan shows Wispr Flow Electron processes (PIDs 55461 and 92525) on mini.local.
- Hermes desktop is running from /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app; main PID 55790, GPU helper 55792, network service helper 55793, and renderer 55815.
- Command output was truncated after the process list, so the ~/.hermes/desktop-ssh directory listing was not fully captured.

## Concepts
- macOS Info.plist version metadata
- Electron desktop app process inspection
- Hermes desktop app
- Wispr Flow

## Files
- `/Applications/Hermes.app/Contents/Info.plist`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/desktop-ssh`

_Importance: 4 · Confidence: 1_
