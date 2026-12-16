---
type: CommandRun
title: Check iCloud synchronization status
description: Investigating iCloud Drive and Desktop/Documents sync settings
resource: agentmemory://observation/obs_mub66clw_5111141f3cbf
tags: ["iCloud synchronization", "macOS defaults system", "iCloud Drive", "macOS configuration", "commandrun"]
timestamp: 2026-09-21T11:36:22.095237+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 3
confidence: 1
---
# Summary

The user executed a series of shell commands to diagnose the current state of iCloud Drive synchronization and managed settings. This was done to determine if Desktop and Documents folders are being synced to iCloud. The local iCloud Documents path was successfully identified.

## Facts
- The command checked managed iCloud settings via com.apple.icloud.managed
- The command checked NSAppSleepDisabled for iCloud Drive container
- iCloud Drive Documents folder found at /Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Documents
- No specific 'doNotSync' restrictions or enabled service flags were returned in the grep output

## Concepts
- iCloud synchronization
- macOS defaults system
- iCloud Drive
- macOS configuration

## Files
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Documents`

_Importance: 3 · Confidence: 1_
