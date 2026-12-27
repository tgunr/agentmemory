---
type: file_write
title: Wrote Swift status-bar app (KiloUsageBar) to /tmp
description: macOS menu-bar app reading kilo usage from a status file
resource: agentmemory://observation/obs_mtn03dns_b154abc6f11f
tags: ["macOS menu bar app", "NSStatusItem", "Swift", "status file polling", "file_write"]
timestamp: 2026-09-04T13:39:37.572298+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Created a minimal Swift macOS menu-bar utility that polls a local status file written by the Hermes kilo usage script and shows the trimmed contents in the status bar, refreshing every 30 seconds. Clicking the item opens the Kilo credits page. Intended as a lightweight companion to the existing kilo usage status generator.

## Facts
- File written: /tmp/KiloUsageBar/main.swift (resolved /private/tmp/KiloUsageBar/main.swift), 1291 bytes
- NSStatusItem displays "Kilo: loading…" initially, reads /Users/davec/.hermes/scripts/kilo_usage_status.txt every 30s via Timer
- Button action opens https://app.kilo.ai/credits via NSWorkspace
- App runs as accessory (no dock icon) via app.setActivationPolicy(.accessory)
- No linter available for .swift files; dirs created

## Concepts
- macOS menu bar app
- NSStatusItem
- Swift
- status file polling

## Files
- `/tmp/KiloUsageBar/main.swift`

_Importance: 4 · Confidence: 1_
