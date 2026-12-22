---
type: FileRead
title: Read mini-suspend.sh lines 38-49
description: macOS script that quits foreground apps to free memory
resource: agentmemory://observation/obs_mta5uobj_d3a56a2697cf
tags: ["shell script", "osascript System Events", "macOS process management", "fileread"]
timestamp: 2026-08-26T13:59:48.893336+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

Read portion of mini-suspend.sh, a macOS shell script that collects running foreground application names via osascript, filters out protected apps into QUIT_APPS, and records free memory before suspension. The gb() helper formats byte values as GiB for display.

## Facts
- File path: /Users/davec/.hermes/scripts/mini-suspend.sh
- File is 111 lines total, 4419 bytes; lines 38-49 were read
- Line 38 defines gb() awk function formatting bytes as "%.1f GiB"
- Lines 41-47 build QUIT_APPS by listing non-background processes via osascript/System Events
- Apps matching ^($PROTECTED)$ are skipped during QUIT_APPS construction
- Line 49 captures MEM_BEFORE using ram_free

## Concepts
- shell script
- osascript System Events
- macOS process management

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 4 · Confidence: 1_
