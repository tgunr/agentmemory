---
type: CommandRun
title: PrusaSlicer processes and log discovery on macOS
description: Investigation of running PrusaSlicer instances and log locations
resource: agentmemory://observation/obs_mupqyo5n_09dfcbf3b796
tags: ["PrusaSlicer", "macOS process inspection", "Sentry crash reporting", "log file discovery", "commandrun"]
timestamp: 2026-10-01T16:27:02.211499+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

A shell command was executed to locate PrusaSlicer logs and inspect running processes. It revealed multiple PrusaSlicer instances, including a stable build and a 3.0.0-alpha12 build, plus a Sentry crashpad handler. The recursive find for PrusaSlicer log files timed out, indicating the log location was not quickly discoverable.

## Facts
- Three PrusaSlicer processes are running as user davec on macOS
- Stable PrusaSlicer at /Applications/Original Prusa Drivers/PrusaSlicer.app/Contents/MacOS/PrusaSlicer (PID 55270)
- Same stable build running --gcodeviewer on /Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode (PID 64425)
- Alpha build PrusaSlicer-3.0.0-alpha12.app running (PID 97649) with crashpad_handler for Sentry crash reporting (PID 97697)
- Sentry crash reporting configured with native minidump ingestion URL and log attachments from ~/Library/Application Support/PrusaSlicer3-dev/ and ~/Library/Caches/.sentry-native/
- find command for PrusaSlicer log files timed out after 180 seconds (exit code 124)
- ~/Library/Logs/ contains directories for many applications but no obvious PrusaSlicer log folder in the listing

## Concepts
- PrusaSlicer
- macOS process inspection
- Sentry crash reporting
- log file discovery

## Files
- `/Applications/Original Prusa Drivers/PrusaSlicer.app/Contents/MacOS/PrusaSlicer`
- `/Applications/PrusaSlicer-3.0.0-alpha12.app/Contents/MacOS/PrusaSlicer`
- `/Users/davec/Library/Logs/`
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/shared_runtime/log.txt`

_Importance: 5 · Confidence: 1_
