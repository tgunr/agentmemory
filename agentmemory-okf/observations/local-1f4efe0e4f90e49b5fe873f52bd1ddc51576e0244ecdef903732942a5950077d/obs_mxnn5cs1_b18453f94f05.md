---
type: FileRead
title: Read KiloUsageBar source code
description: Inspecting the macOS menu bar usage meter implementation
resource: agentmemory://observation/obs_mxnn5cs1_b18453f94f05
tags: ["macOS menu bar app", "Swift AppKit", "polling mechanism", "JSON status monitoring", "fileread"]
timestamp: 2026-12-14T19:03:50.257807+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user inspected the source code for KiloUsageBar, a Swift-based macOS menu bar utility. This utility monitors Hermes session usage by polling a JSON status file and handles data staleness by executing a Python collector script.

## Facts
- Language: Swift (macOS AppKit)
- Reads status from ~/.hermes/scripts/kilo_usage_status.json
- Falls back to .txt mirror if JSON is unavailable
- Polls every 15s; triggers kilo_usage.py if data is >45s old
- Provides a clickable menu bar item that opens https://app.kilo.ai/credits

## Concepts
- macOS menu bar app
- Swift AppKit
- polling mechanism
- JSON status monitoring

## Files
- `/Users/davec/.hermes/scripts/KiloUsageBar.src/main.swift`

_Importance: 3 · Confidence: 1_
