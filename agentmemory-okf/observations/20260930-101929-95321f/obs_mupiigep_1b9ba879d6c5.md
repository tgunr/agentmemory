---
type: CommandRun
title: gcode-stack-analyze.py crashes with TypeError on NoneType
description: /tmp/multiboard/gcode-stack-analyze.py line 60
resource: agentmemory://observation/obs_mupiigep_1b9ba879d6c5
tags: ["GCode analysis", "Python TypeError", "NoneType subscriptable", "pipeline exit code masking", "commandrun"]
timestamp: 2026-10-01T12:30:28.748467+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The gcode-stack-analyze.py script was executed against a Multiboard GCode file but crashed with a TypeError when attempting to subscript a NoneType object at line 60. The exit code 0 is misleading because it reflects the head command in the pipeline rather than the Python script. The run must be re-run without piping to obtain the real exit code and full error output.

## Facts
- Command copied '/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode' to /tmp/multiboard/input.gcode and ran python3 gcode-stack-analyze.py input.gcode
- Script failed at line 60: cur['dE'] += de; cur['moves'] += 1
- Error: TypeError: 'NoneType' object is not subscriptable
- Reported exit_code 0 belongs to the head pipeline command, not the Python script; the run should be treated as FAILED
- Hint advises re-running without the pipe to get the real exit code and full output

## Concepts
- GCode analysis
- Python TypeError
- NoneType subscriptable
- pipeline exit code masking

## Files
- `/tmp/multiboard/gcode-stack-analyze.py`
- `/tmp/multiboard/input.gcode`
- `/Volumes/projects/3D/Multiboard/Multiboard_0.6n_0.2mm_PETG_XLIS_18m.gcode`

_Importance: 5 · Confidence: 1_
