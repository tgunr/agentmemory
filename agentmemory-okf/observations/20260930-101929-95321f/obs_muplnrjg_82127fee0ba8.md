---
type: CommandRun
title: Final gate tests pass but shipping copy to share fails due to path bug
description: multiboard_gapfill.py validation and share copy attempt in /tmp/multiboard
resource: agentmemory://observation/obs_muplnrjg_82127fee0ba8
tags: ["gcode gapfill multiboard", "toolchange modes M600 custom", "same-extruder refusal guard", "filled-file refusal guard", "path variable misuse cp failure", "commandrun"]
timestamp: 2026-10-01T13:58:35.303946+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 6
confidence: 1
---
# Summary

All functional tests passed: both M600 and custom toolchange modes produce a single extruded plane at Z=6.4, same-tool and already-filled-file refusals exit non-zero with clear errors. The shipping step partially failed because SK points to the script file rather than its scripts directory, so the two Python files were not copied or verified against the share; only gap66.gcode was copied. The share still holds older 08:16 copies of the Python files whose currency is now unverified.

## Facts
- M600 mode verification: plane Z=6.4 present exactly once with extrusion: True
- Custom mode verification: plane Z=6.4 present exactly once with extrusion: True
- M600 toolchange count in output: 2
- Custom mode emitted M900 T1;PICK T1 at line 162 and M900 T0;PICK T0 at line 169
- Same-tool refusal (tool 4 separator equals main extruder T4) exits with code 1 and prints error
- Filled-file refusal (gap66.gcode with tool 1) exits with code 1 and prints error
- SK variable is set to the script file path itself (/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py), not its parent directory
- cp $SK/multiboard_gapfill.py and cp $SK/MultiboardGapFill.py both failed: "Not a directory"
- cmp verification of both python files also failed for the same reason
- gap66.gcode copy to share succeeded: Multiboard_0.6n_0.2mm_PETG_XLIS_18m_gapfill-at-object-start.gcode created (1239642 bytes)
- Share already contained multiboard_gapfill.py (28630 bytes) and MultiboardGapFill.py (32841 bytes) from 08:16 timestamps
- Temporary test files m600.gcode, cust.gcode, z.gcode were cleaned up

## Concepts
- gcode gapfill multiboard
- toolchange modes M600 custom
- same-extruder refusal guard
- filled-file refusal guard
- path variable misuse cp failure

## Files
- `/tmp/multiboard/gap66.gcode`
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m_gapfill-at-object-start.gcode`
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/multiboard_gapfill.py`
- `/Volumes/projects/3D/Multiboard/multiboard_gapfill.py`
- `/Volumes/projects/3D/Multiboard/MultiboardGapFill.py`

_Importance: 6 · Confidence: 1_
