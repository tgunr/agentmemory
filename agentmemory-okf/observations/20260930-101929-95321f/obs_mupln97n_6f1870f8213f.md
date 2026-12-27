---
type: CommandRun
title: Checked gap-fill re-anchor extrusion deltas in d2.gcode
description: Python inspection of E values around separator markers
resource: agentmemory://observation/obs_mupln97n_6f1870f8213f
tags: ["G-code", "extrusion delta", "gap-fill", "re-anchor", "commandrun"]
timestamp: 2026-10-01T13:58:11.552867+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The terminal check confirmed that gap-fill re-anchor extrusion segments in d2.gcode advance E by 0.50 at each relevant move. This validates the expected extrusion behavior around the separator/re-anchor regions.

## Facts
- Command ran in /tmp/multiboard and exited with code 0.
- Inspected d2.gcode lines containing "gap-fill E re-anchor".
- Re-anchor-related extruding moves occurred at lines 202, 203, 211, 212, 405, 406, 414, and 415.
- Each checked extruding move advanced E by 0.50.
- Observed E values included 32.50 to 33.00 and 64.50 to 65.00.

## Concepts
- G-code
- extrusion delta
- gap-fill
- re-anchor

## Files
- `d2.gcode`

_Importance: 4 · Confidence: 1_
