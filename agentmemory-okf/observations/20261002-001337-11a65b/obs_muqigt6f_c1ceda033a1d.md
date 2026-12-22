---
type: Search
title: Search for _refresh_scan_feedback function definition
description: Found in app.py at line 45
resource: agentmemory://observation/obs_muqigt6f_c1ceda033a1d
tags: ["scan feedback persistence", "human-in-the-loop tagging", "XMP sidecar", "search"]
timestamp: 2026-10-02T05:16:58.164860+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

Search located the _refresh_scan_feedback function definition in app.py. The function preserves human feedback during rescans by re-evaluating derived tags through the feedback artifact, ensuring deleted axes don't resurrect and confirmed axes aren't clobbered by fresh guesses. Failures are non-fatal since the XMP sidecar is the primary artifact.

## Facts
- Function _refresh_scan_feedback(image_path: Path) -> None defined at line 45 in app.py
- Function honors persisted human feedback at scan time; prevents deleted axes from resurrecting
- Confirmed/overridden axes are not clobbered by fresh analyzer guesses
- Failures never abort a scan — the XMP sidecar is the primary artifact
- Imports apply_feedback_at_scan and validate_axis_key from imgtagplus.tags

## Concepts
- scan feedback persistence
- human-in-the-loop tagging
- XMP sidecar

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
