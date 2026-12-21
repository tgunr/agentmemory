---
type: file_write
title: Write Cura post-processing script MultiboardGapFill.py
description: Created in /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/
resource: agentmemory://observation/obs_mupk2lsl_a5b180024b8a
tags: ["Cura post-processing script", "gcode post-processing", "3D printing", "MultiboardGapFill", "Python plugin", "UM.Logger", "file_write"]
timestamp: 2026-10-01T13:14:08.458547+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A Cura post-processing Python script was written to the gcode-stacked-prints skills folder. The MultiboardGapFill.py wrapper inserts a separator layer between stacked objects using a different extruder so parts do not fuse, validating output in place before applying. It was written successfully, though Pyright flags unresolved Cura imports (UM.Logger, relative import), which is expected outside the Cura plugin environment.

## Facts
- Wrote 2438 bytes to /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py
- Directories created, file verified true, lint status ok
- Script is a Cura post-processing wrapper that inserts separator layers in vertical air gaps between stacked objects using a different extruder
- Imports UM.Logger and relative module MultiboardGapFillCore; Execute() raises NotImplementedError (to be replaced below)
- LSP diagnostics report unresolved imports for UM.Logger and . (Cura-specific modules not in standalone LSP environment)

## Concepts
- Cura post-processing script
- gcode post-processing
- 3D printing
- MultiboardGapFill
- Python plugin
- UM.Logger

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`

_Importance: 5 · Confidence: 1_
