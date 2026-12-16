---
type: Search
title: Search for Kilo usage components
description: Searching .hermes directory for usage meters and notifications
resource: agentmemory://observation/obs_mxop5mib_d489145c9b82
tags: ["inter-process communication", "macOS menu bar app", "JSON status file", "kilo usage", "search"]
timestamp: 2026-12-15T12:47:48.275859+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 4
confidence: 1
---
# Summary

The search identified the integration between a Python script (kilo_usage.py) and a Swift macOS menu bar application (KiloUsageBar). The Python script writes usage data to a JSON file which the Swift app then consumes.

## Facts
- Found 14 matches across 4 files related to "kilo usage".
- kilo_usage.py manages status files: kilo_usage_status.json and kilo_usage_status.txt.
- KiloUsageBar.src/main.swift is a macOS menu bar app that reads the JSON status file.
- The system uses a Python script to fetch usage and a Swift app to display it.

## Concepts
- inter-process communication
- macOS menu bar app
- JSON status file
- kilo usage

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`
- `/Users/davec/.hermes/scripts/KiloUsageBar.src/main.swift`
- `/Users/davec/.hermes/.gitignore`

_Importance: 4 · Confidence: 1_
