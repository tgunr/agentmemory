---
type: discovery
title: Skill Discovery: interactive-image-processing
description: Reviewing patterns for building Tkinter GUI wrappers for CLI tools
resource: agentmemory://observation/obs_mws7xjt6_58218c00f4c1
tags: ["Tkinter GUI", "live preview", "CLI wrapper", "event tracing", "garbage collection prevention", "image-processing", "discovery"]
timestamp: 2026-11-22T19:17:00.422223+00:00
source: agentmemory
session_id: 20260806_084129_e170ed
importance: 5
confidence: 1
---
# Summary

The user accessed the 'interactive-image-processing' skill documentation. This skill provides a structured methodology for building Tkinter-based GUIs that provide live previews for CLI-based image manipulation tools.

## Facts
- Core pattern involves wrapping CLI tools using sys.path.insert to reuse existing logic.
- Uses Tkinter Scale widgets bound to DoubleVar/IntVar with trace_add("write", ...) for live updates.
- Critical requirement: ImageTk.PhotoImage must be stored as an instance attribute to prevent garbage collection.
- Recommended slider ranges: Hole/feature sizes (0.1–3.0 mm), Spacing/pitch (0.5–40.0), Image dimensions (up to 9600 px).
- Handling rapid slider drags requires catching TclError in the refresh loop.

## Concepts
- Tkinter GUI
- live preview
- CLI wrapper
- event tracing
- garbage collection prevention
- image-processing

## Files
- `software-development/interactive-image-processing/SKILL.md`

_Importance: 5 · Confidence: 1_
