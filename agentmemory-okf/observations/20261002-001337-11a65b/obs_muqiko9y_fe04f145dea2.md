---
type: Search
title: Search for _refresh_scan_feedback in app.py
description: Locating function definition and usage in app.py
resource: agentmemory://observation/obs_muqiko9y_fe04f145dea2
tags: ["human feedback persistence", "tagging workflow", "feedback artifact", "XMP metadata", "search"]
timestamp: 2026-10-02T05:19:58.435067+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 6
confidence: 1
---
# Summary

The search identified the definition and usage of the _refresh_scan_feedback function. This function is critical for maintaining human-verified tag accuracy during re-scans by re-evaluating derived tags against feedback artifacts.

## Facts
- Function _refresh_scan_feedback(image_path: Path) is defined at line 45 of app.py.
- The function is designed to honor persisted human feedback during rescans to prevent clobbering user overrides with fresh analyzer guesses.
- The function is called at line 317 within a processing loop.

## Concepts
- human feedback persistence
- tagging workflow
- feedback artifact
- XMP metadata

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
