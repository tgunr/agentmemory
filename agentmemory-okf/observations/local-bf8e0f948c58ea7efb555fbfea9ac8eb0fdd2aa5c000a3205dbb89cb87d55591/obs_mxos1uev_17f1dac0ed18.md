---
type: CommandRun
title: List active windows via Swift script
description: Executing a Swift script to query window list via CoreGraphics
resource: agentmemory://observation/obs_mxos1uev_17f1dac0ed18
tags: ["CoreGraphics", "macOS window management", "Swift scripting", "process inspection", "commandrun"]
timestamp: 2026-12-15T14:08:50.743401+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 3
confidence: 1
---
# Summary

The user ran a temporary Swift script to inspect the system's running windows. This was used to identify active processes and window properties, specifically looking for Hermes and security-related agents.

## Facts
- The script uses CGWindowListCopyWindowInfo to fetch all window metadata.
- Filtered output for specific keywords: security, warp, userNotification, coreservices, hermes.
- Detected processes: SecurityAgent (pid=86152), Zed (pid=2137), and Hermes (pid=2086).
- Hermes process is running with window dimensions 2967x1336 and 500x500.

## Concepts
- CoreGraphics
- macOS window management
- Swift scripting
- process inspection

## Files
- `~/.hermes/cache/scratch/winlist.swift`

_Importance: 3 · Confidence: 1_
