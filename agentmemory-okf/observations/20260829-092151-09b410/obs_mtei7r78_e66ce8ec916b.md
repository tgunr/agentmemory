---
type: CommandRun
title: Test gcode_resume.py functionality
description: Verifying G-code slicing/resumption script accuracy
resource: agentmemory://observation/obs_mtei7r78_e66ce8ec916b
tags: ["G-code resumption", "G-code parsing", "3D printing", "commandrun"]
timestamp: 2026-08-29T14:56:59.248322+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

Executed the gcode_resume.py script to test its ability to create a resumed G-code file from a specific start point. The script successfully truncated the file by removing lines prior to the target Z-height without modifying the original file.

## Facts
- Input file: /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode
- Original line count: 1,022,138
- Resumed file line count: 993,471
- Resumption parameters: --start 0.87, resulting in Resume Z=0.98
- Operation removed 28,685 lines (3% of file) to cut through layer Z=0.8

## Concepts
- G-code resumption
- G-code parsing
- 3D printing

## Files
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`
- `/tmp/gr_test/Paint Cones.gcode`
- `/tmp/gr_test/Paint Cones_resume.gcode`

_Importance: 5 · Confidence: 1_
