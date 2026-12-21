---
type: CommandRun
title: Spotlight indexing status and mds activity on /Volumes/ai
description: macOS metadata server diagnostics for volume /Volumes/ai
resource: agentmemory://observation/obs_mwa5s0iz_054e2d1354ae
tags: ["Spotlight indexing", "mds metadata server", "mdworker_shared", "macOS metadata diagnostics", "commandrun"]
timestamp: 2026-11-10T03:56:51.743956+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

Ran macOS Spotlight diagnostics on /Volumes/ai to check indexing health and metadata server activity. Output confirms server search is enabled, mds and mdworker_shared processes are actively indexing, and directory traversal of the ollama models blobs folder succeeded. This suggests Spotlight indexing is operational on the volume containing AI model data.

## Facts
- Spotlight server search is enabled on /System/Volumes/Data/Volumes/ai
- mds process (PID 138) running at 13.8% CPU for over 7 days
- mds_stores processes (PID 414, 3026) running with minimal CPU usage
- Multiple mdworker_shared processes active, several at 3.7-8.7% CPU
- Directory listing of /Volumes/ai/ollama/.ollama/models/blobs completed successfully

## Concepts
- Spotlight indexing
- mds metadata server
- mdworker_shared
- macOS metadata diagnostics

## Files
- `/Volumes/ai`
- `/System/Volumes/Data/Volumes/ai`
- `/Volumes/ai/ollama/.ollama/models/blobs`
- `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/Metadata.framework/Versions/A/Support/mds`

_Importance: 4 · Confidence: 1_
