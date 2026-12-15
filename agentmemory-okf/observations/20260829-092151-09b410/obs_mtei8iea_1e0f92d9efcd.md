---
type: CommandRun
title: Execute G-code resume script
description: Generating a resumed G-code file from a specific Z-height
resource: agentmemory://observation/obs_mtei8iea_1e0f92d9efcd
tags: ["G-code", "3D printing resume", "file manipulation", "commandrun"]
timestamp: 2026-08-29T14:57:34.495806+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

The gcode_resume.py script was run to create a new G-code file that resumes printing from a specific Z-height. The process successfully stripped the initial layers and injected necessary temperature and extrusion commands to prepare the machine for resuming.

## Facts
- Input file: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode
- Target start height parameter: 0.87
- Script calculated resume Z=0.98, cutting 28685 lines (3% of file)
- Output file: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m_resume.gcode
- The original G-code file remains intact with 1,022,138 lines

## Concepts
- G-code
- 3D printing resume
- file manipulation

## Files
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m_resume.gcode`

_Importance: 5 · Confidence: 1_
