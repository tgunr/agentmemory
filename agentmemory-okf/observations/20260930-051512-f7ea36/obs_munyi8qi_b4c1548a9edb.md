---
type: FileRead
title: Read KiloUsageBar Swift source
description: Inspecting macOS menu bar usage meter implementation
resource: agentmemory://observation/obs_munyi8qi_b4c1548a9edb
tags: ["macOS menu bar app", "Swift AppKit", "polling mechanism", "JSON data parsing", "macOS NSStatusItem", "fileread"]
timestamp: 2026-09-30T10:22:40.311411+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

The user inspected the source code of the KiloUsageBar utility. This reveals how the system monitors and displays Kilo AI credit usage and session metadata in the macOS menu bar.

## Facts
- The tool is a Swift-based macOS menu bar app (`KiloUsageBar`).
- It reads usage data from `~/.hermes/scripts/kilo_usage_status.json`.
- It implements a polling mechanism every 15s with a 45s staleness threshold.
- If data is stale, it invokes `~/.hermes/scripts/kilo_usage.py` directly.
- The status bar item displays a `display` string and provides tooltips with provider/model info.

## Concepts
- macOS menu bar app
- Swift AppKit
- polling mechanism
- JSON data parsing
- macOS NSStatusItem

## Files
- `~/.hermes/scripts/KiloUsageBar.src/main.swift`
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 3 · Confidence: 1_
