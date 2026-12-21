---
type: CommandRun
title: Tested gcode_resume.py on Paint Cones G-code
description: Ran resume at start 0.87 and inspected the generated G-code header
resource: agentmemory://observation/obs_mtehv6ov_1c1864b918d3
tags: ["G-code resume", "layer height and Z slicing", "Python scripting", "G-code layer transitions", "commandrun"]
timestamp: 2026-08-29T14:47:12.796343+00:00
source: agentmemory
session_id: 20260829_092151_09b410
importance: 5
confidence: 1
---
# Summary

The user ran a G-code resume operation on a large Paint Cones print and confirmed the output begins at Z=0.98 with machine startup and layer-change markers. The resume removed about 3% of the original file, but the follow-up verification crashed due to a missing Python import, so the full first-;Z search was not completed.

## Facts
- Command ran from /Users/davec/hermes-knowledge/scripts and invoked gcode_resume.py on /Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode with --start 0.87, writing /tmp/cones_resume.gcode.
- Tool reported Resume Z=0.98, cut through layer Z=0.8, removed 3% of the file (28685 lines), and Relocate=no.
- Resumed file /tmp/cones_resume.gcode contains 993471 lines.
- The first 20 lines show a gcode_resume header, temperature commands, M82 absolute extrusion, ;LAYER_CHANGE, and ;Z:0.98 at line index 19.
- The verification heredoc failed with NameError: name 're' is not defined at line 7 because the script did not import re, preventing the intended regex search for the first ;Z in the resumed file.

## Concepts
- G-code resume
- layer height and Z slicing
- Python scripting
- G-code layer transitions

## Files
- `/Users/davec/hermes-knowledge/scripts/gcode_resume.py`
- `/Users/davec/Downloads/Paint Cones_0.6n_0.2mm_PETG,PLA_XLIS_4h36m.gcode`
- `/tmp/cones_resume.gcode`

_Importance: 5 · Confidence: 1_
