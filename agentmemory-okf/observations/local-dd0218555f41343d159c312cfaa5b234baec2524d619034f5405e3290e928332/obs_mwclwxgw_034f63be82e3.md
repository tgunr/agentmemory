---
type: discovery
title: BetterTouchTool installation discovered on macOS Mini.local
description: Terminal reconnaissance of BTT app support and preferences
resource: agentmemory://observation/obs_mwclwxgw_034f63be82e3
tags: ["BetterTouchTool", "macOS application support", "plist configuration", "BTTClipboardManager", "discovery"]
timestamp: 2026-11-11T21:04:07.276926+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

A terminal command confirmed BetterTouchTool is installed on macOS host Mini.local for user davec, with extensive application support data and preference plists present, though the app bundle was not located in /Applications. Multiple btt_data_store version directories indicate the application has been updated over time.

## Facts
- Hostname is Mini.local; user is davec
- /Applications/BetterTouchTool.app was not found
- Application support directory exists at /Users/davec/Library/Application Support/BetterTouchTool
- Support contents include AI folder, BTTClipboardManager sqlite databases, Backups, Files, Logs, Plugins, PresetBundles
- btt_data_store versions present: 6.637 (build 2026071306), 6.723 (build 2026081301), 6.954 (build 2026101902)
- Preference plists found: com.hegenberg.BetterTouchTool.plist and com.hegenberg.bettertouchtool-setapp.plist

## Concepts
- BetterTouchTool
- macOS application support
- plist configuration
- BTTClipboardManager

## Files
- `/Users/davec/Library/Application Support/BetterTouchTool`
- `~/Library/Preferences/com.hegenberg.BetterTouchTool.plist`
- `~/Library/Preferences/com.hegenberg.bettertouchtool-setapp.plist`

_Importance: 3 · Confidence: 1_
