---
type: discovery
title: Background app memory usage survey
description: Terminal ps query filtering target macOS utilities
resource: agentmemory://observation/obs_mta5t4bc_b4460b490b17
tags: ["macOS background applications", "RSS memory", "ps process monitoring", "discovery"]
timestamp: 2026-08-26T13:58:36.307291+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

A terminal command surveyed resident memory usage of target background applications on macOS using ps, grep, awk, and sort. Paste consumed the most RSS at 36.2 MB, followed by Typinator (23.7 MB) and Supercharge (21.4 MB). This establishes a baseline of memory footprint for utilities that may interact with or affect the development environment.

## Facts
- Paste (PID 1362): 36.2 MB RSS
- Typinator (PID 1353): 23.7 MB RSS
- Supercharge (PID 1335): 21.4 MB RSS
- PopClip (PID 1320): 16.8 MB RSS
- Dropzone (PID 1336): 14.1 MB RSS
- ScreenFloat (PID 1355): 12.4 MB RSS
- HazelHelper (PID 1275): 7.7 MB RSS
- Paletro (PID 1334): 6.7 MB RSS
- Hazel (PID 1287): 5.2 MB RSS
- PopClipEventMonitorSetapp (PID 1654): 4.1 MB RSS
- HazelFinderSyncExtension (PID 89381): 1.9 MB RSS
- RaycastAppIntents (PID 1116): 0.1 MB RSS
- Command exit code: 0

## Concepts
- macOS background applications
- RSS memory
- ps process monitoring

_Importance: 3 · Confidence: 1_
