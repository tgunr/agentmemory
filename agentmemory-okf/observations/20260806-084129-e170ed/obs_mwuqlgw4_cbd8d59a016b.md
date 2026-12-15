---
type: discovery
title: Skill Discovery: interactive-image-processing
description: Detailed patterns for building Tkinter GUI image wrappers
resource: agentmemory://observation/obs_mwuqlgw4_cbd8d59a016b
tags: ["Tkinter GUI", "live preview", "PIL alpha channel", "ImageTk.PhotoImage garbage collection", "parameter tracing", "discovery"]
timestamp: 2026-11-24T13:35:01.828510+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'interactive-image-processing' skill documentation. This skill provides specific implementation patterns for creating Tkinter GUIs that wrap CLI image tools with real-time slider updates and live previews.

## Facts
- Core pattern involves importing CLI modules via sys.path.insert to reuse logic.
- Live preview is achieved by tracing parameter variables (trace_add) to trigger re-processing.
- PIL Alpha Channel pitfall: drawing nested filled ellipses requires mapping alpha from 255 (outer) to 0 (inner) to avoid semi-transparent backgrounds.
- Tkinter requirement: PhotoImage objects must be stored as instance attributes to prevent garbage collection.

## Concepts
- Tkinter GUI
- live preview
- PIL alpha channel
- ImageTk.PhotoImage garbage collection
- parameter tracing

_Importance: 5 · Confidence: 1_
