---
type: CommandRun
title: Inspected d.gcode seam gaps and tool changes in /tmp/multiboard
description: Verified D seam separator layers and gap-fill E rebase/restore pairing
resource: agentmemory://observation/obs_mupk1y9j_ca8cc58d2d2d
tags: ["G-code", "multiboard printing", "gap-fill E rebase/restore", "tool change T0/T1", "commandrun"]
timestamp: 2026-10-01T13:13:37.970426+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

Ran awk/grep commands against d.gcode to inspect two multi-object seam sections and verify gap-fill E extrusion rebase/restore pairing. The output confirms separator layers use T1 with G92 E0 rebase and G92 E restore before switching back to T0, ensuring main-flow extrusion values remain continuous across object boundaries.

## Facts
- Working directory: /tmp/multiboard, file: d.gcode
- D seam 1: separator at Z=6.4 (lines 152-178), object 2 resumes at Z=6.6
- D seam 2: separator at Z=13.0 (lines 312-340), object 3 resumes at Z=13.2
- Gap-fill rebase/restore pairs at lines 163/169 (G92 E0 / G92 E64) and 462/468 (G92 E0 / G92 E128)
- Tool changes: T0 at line 4, T1 separator at lines 162/461, T0 restore at lines 170/469

## Concepts
- G-code
- multiboard printing
- gap-fill E rebase/restore
- tool change T0/T1

## Files
- `/tmp/multiboard/d.gcode`

_Importance: 5 · Confidence: 1_
