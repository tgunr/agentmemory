---
type: CommandRun
title: Inspected Freefall app config, history, and runtime state
description: Terminal command read readiness.json, history.json, Info.plist, and checked for running process
resource: agentmemory://observation/obs_mxvzlm9c_af6f13faf0d0
tags: ["Freefall macOS automation app", "readiness.json configuration", "command history log", "Info.plist CFBundleShortVersionString", "pgrep process check", "commandrun"]
timestamp: 2026-12-20T15:14:33.840426+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the local Freefall application by reading its readiness and history JSON files, checking the Info.plist version string, listing the MacOS binary, and probing for a running process. The app is installed at version 0.3.0 with accessibility, microphone, and screen recording permissions granted, but it is not currently running. The history log shows two refused attempts to open Safari in guide mode.

## Facts
- Freefall app version 0.3.0 installed at /Applications/Freefall.app
- readiness.json shows accessibility=true, microphone=allowed, screen_recording=true, provider=Local, version=1, checked_at=2026-12-20T13:19:17Z
- history.json contains two stopped guide mode entries titled "Open Safari" and "Open the Safari app", both refused with note "guide mode never acts"
- pgrep returned no results, so Freefall is not currently running
- Command exited with code 0 and no error

## Concepts
- Freefall macOS automation app
- readiness.json configuration
- command history log
- Info.plist CFBundleShortVersionString
- pgrep process check

## Files
- `~/Library/Application Support/Freefall/readiness.json`
- `~/Library/Application Support/Freefall/history.json`
- `/Applications/Freefall.app/Contents/Info.plist`
- `/Applications/Freefall.app/Contents/MacOS/Freefall`

_Importance: 4 · Confidence: 1_
