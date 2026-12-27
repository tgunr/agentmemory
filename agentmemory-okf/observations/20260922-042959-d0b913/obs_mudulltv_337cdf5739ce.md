---
type: CommandRun
title: Read OpenWarp app version from Info.plist via PlistBuddy
description: Terminal command extracted CFBundleShortVersionString, CFBundleVersion, and WarpChannel keys
resource: agentmemory://observation/obs_mudulltv_337cdf5739ce
tags: ["macOS Info.plist", "PlistBuddy", "CFBundleShortVersionString", "app bundle versioning", "commandrun"]
timestamp: 2026-09-23T08:35:37.023752+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command used PlistBuddy to print version and channel metadata from the OpenWarp macOS app bundle's Info.plist. The app reports version 0.1.0 with build 20260518.185731, and the WarpChannel entry is absent. This confirms the installed application versioning details for compatibility or debugging purposes.

## Facts
- OpenWarp.app CFBundleShortVersionString is 0.1.0
- OpenWarp.app CFBundleVersion is 20260518.185731
- WarpChannel key does not exist in Info.plist
- PlistBuddy executed against /Applications/OpenWarp.app/Contents/Info.plist

## Concepts
- macOS Info.plist
- PlistBuddy
- CFBundleShortVersionString
- app bundle versioning

## Files
- `/Applications/OpenWarp.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
